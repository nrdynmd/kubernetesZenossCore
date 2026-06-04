# Known Gaps

An honest inventory of what is missing, broken, or needs a workaround in this
Kubernetes deployment of Zenoss Core 6.3.2. Priority levels: **Critical** (blocks
production use), **Significant** (requires a workaround to use the feature), **Operational**
(runs fine, but missing something you'd want in production), **Not Implemented** (out of scope
for this migration, foundation is present).

See [MIGRATION-JOURNEY.md](MIGRATION-JOURNEY.md) for background on architectural decisions
that led to some of these gaps.

---

## Critical

### ZenPack Installation Not Supported In-Cluster

**What breaks:** ZenPacks are Zenoss plugin packages that add device support (e.g., AWS,
VMware, Cisco). In ControlCenter, they were installed via `zenpack --install` which writes
to the shared `/opt/zenoss` filesystem. In this deployment, `/opt/zenoss` is baked into the
container image — installing a ZenPack into a running pod modifies ephemeral container
storage that disappears on restart.

**Symptom:** ZenPack installs appear to succeed but are gone after any pod restart.

**Root cause:** The CC model treated the entire Zenoss installation directory as a shared
persistent volume managed by CC. The K8s model correctly treats the container image as
immutable and mounts only `var/` as persistent storage.

**Current workaround:** Install ZenPacks into the base image before building. The `xeenose`
project (see repository history) pre-installs ZenPacks and builds a custom image derived
from `zenoss/core_6.3:6.3.2_1`. All manifests can be updated to reference that custom image.

**Correct long-term fix:** Build a custom image that includes required ZenPacks baked in.
Maintain a `Dockerfile` derived from `zenoss/core_6.3:6.3.2_1` that runs `zenpack --install`
at build time. Push to a private registry and update all manifest image references. This
is the only production-safe approach.

---

### ControlCenter UI Not Available (Advanced Tab / Service Management)

**What breaks:** The Zenoss UI has an "Advanced" tab that includes a ControlCenter-powered
service management view. It makes REST API calls to the CC `serviced` binary to list, start,
stop, and restart Zenoss services. There is no `serviced` process in this deployment.

**Symptom:** The Advanced tab in the Zenoss UI returns errors or shows empty service lists.
Any UI action that triggers a CC REST call fails silently or with a 502/connection error.

**Current workaround:** Use `kubectl` directly for all service management:

```bash
# Restart a service
kubectl rollout restart deployment/zope -n zenoss

# Scale a service
kubectl scale deployment/zeneventd --replicas=2 -n zenoss

# View service logs
kubectl logs -n zenoss deployment/zope --follow
```

**Correct long-term fix:** Implement a CC REST API shim — a small service that accepts
CC-format API calls (`/zport/dmd/services/...`) and translates them to Kubernetes API calls.
This is a significant engineering effort. Alternatively, the Advanced tab can be disabled
via Zenoss configuration if the UI error is disruptive.

---

### Job Logs Not Available in UI

**What breaks:** Zenoss background jobs (scheduled discovery, model collection, report
generation) run via `zenjobs`. The Zenoss UI displays job output by reading log files from
a shared filesystem path. In this deployment, `zenjobs` and `zope` run in separate pods
with no shared log storage.

**Symptom:** Job output in the Zenoss UI ("Jobs" view) is empty or shows only the job
status, not the log lines.

**Current workaround:** Read job logs directly from the zenjobs pod:

```bash
kubectl exec -n zenoss deployment/zenjobs -- \
  tail -100 /opt/zenoss/log/zenjobs.log
```

**Correct long-term fix:** Mount a shared log volume (ReadWriteMany PVC, NFS, or a log
aggregation sidecar) accessible to both `zenjobs` and `zope`. Alternatively, redirect
Zenoss job logging to stdout and use a log aggregation stack (Loki, Elasticsearch) that
the UI can query.

---

### No TLS / HTTPS

**What breaks:** All traffic between clients and the Zenoss UI travels over HTTP on
NodePort 30980. Credentials (admin password) are sent in cleartext.

**Symptom:** Browser shows "Not Secure" warning. No HTTPS.

**Current workaround:** None. Do not expose NodePort 30980 to untrusted networks.

**Correct long-term fix:** Add a Kubernetes Ingress with TLS termination in front of
`zproxy`. cert-manager can provision Let's Encrypt certificates automatically. The
`zproxy` Deployment does not need modification — it already handles internal reverse
proxy logic. TLS terminates at the Ingress layer.

---

### Default Credentials Are Well-Known Defaults

**What breaks:** The default `admin/zenoss` UI password and all service passwords
(`AMQP_PASSWORD: zenoss`, `MARIADB_MODEL_PASSWORD: zenoss`, etc.) are the publicly
documented Zenoss Core 6.3.2 defaults from the ControlCenter deployment template.

**Risk:** Any network-reachable deployment with default credentials is immediately
compromised.

**Required action:** Change all credentials in `secrets.yaml` and the matching values in
`configmap.yaml` before any network-exposed deployment. See INSTALL.md for the list of
fields that must be changed.

---

## Significant

### global.conf Credentials Are Plaintext in ConfigMap

**What:** `global.conf` in the `zenoss-config` ConfigMap contains database passwords,
RabbitMQ credentials, and Redis URLs in plaintext — for example:

```
zodb-password zenoss
amqppassword zenoss
```

Anyone with `kubectl get configmap -n zenoss` access can read all service credentials.
Because `configmap.yaml` is committed to git, these values are also visible in version
control history.

**Why it exists:** Zenoss's config system reads `global.conf` as a literal key-value file.
There is no environment variable substitution — `${MY_SECRET}` in `global.conf` is passed
literally to the application, not expanded. This matches the original ControlCenter model
where `global.conf` was also a plaintext rendered file, but in CC it was rendered at
runtime from a secure store and never persisted to disk in a shared location.

**Current mitigation:** Restrict ConfigMap read access in the `zenoss` namespace using
Kubernetes RBAC. Grant `get`/`list` on ConfigMaps only to service accounts that require
it, and deny it to general cluster users:

```yaml
# Example: deny configmap read to default service account
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: deny-configmap-read
  namespace: zenoss
rules: []   # no rules = no access beyond cluster defaults
```

In practice, restrict who can `kubectl exec` into pods or `kubectl get configmap` in the
`zenoss` namespace. Do not expose the Kubernetes API server to untrusted networks.

**Long-term fix:** Add an initContainer to each pod that renders `global.conf` at startup
from a Secret, then writes it to an `emptyDir` volume mounted by the main container. The
ConfigMap holds only the template (with placeholder tokens, no values); the Secret holds
the credentials. The main container mounts the `emptyDir`, not the ConfigMap directly.
No cleartext credentials ever appear in a ConfigMap or in git.

```
initContainer (render-config):
  reads: Secret zenoss-secrets
  reads: ConfigMap global.conf.tmpl (template with ${ZODB_PASSWORD} tokens)
  writes: /etc/zenoss/global.conf on emptyDir volume
  tool: envsubst or a small Python script

main container:
  mounts: emptyDir at /opt/zenoss/etc/global.conf
```

---

### opentsdb-proxy Is a Temporary Shim

**What:** `infrastructure/opentsdb-proxy.yaml` serves two purposes. On the **write path**,
MetricConsumer's `OpenTsdbClientPool` validates connections by sending an OpenTSDB telnet
`version\n` command; VictoriaMetrics does not implement this command and returns an error,
causing the pool to mark every connection invalid — the proxy intercepts `version\n` and
returns a well-formed stub response. On the **read path**, CentralQuery queries device
metrics via the OpenTSDB HTTP `/api/query` endpoint; VictoriaMetrics does not implement
this endpoint on any port — the proxy translates these requests to VictoriaMetrics PromQL
and converts responses back to OpenTSDB format so the Zenoss UI graphs work.

**Risk:** An additional network hop for all metrics ingestion and all graph queries. Extra
pod to maintain. Python asyncio proxy is simple but adds a failure mode on both pipelines.

**Long-term fix options:**

Write-path options (fix the `version\n` issue):
1. File an upstream issue with VictoriaMetrics to implement the `version` telnet stub. The
   response content is irrelevant — MetricConsumer only checks that a response arrives.
2. Patch MetricConsumer's `OpenTsdbClientPool` to disable `setTestOnBorrow`. Requires
   Java source changes to the metric-consumer-app project.

Read-path options (fix the CentralQuery `/api/query` issue):
1. Patch CentralQuery to query VictoriaMetrics via PromQL or the Prometheus remote-read
   API instead of OpenTSDB HTTP. Requires Java source changes to the centralquery project.

Removing the proxy entirely requires addressing both paths independently.

See [MIGRATION-JOURNEY.md](MIGRATION-JOURNEY.md) for full diagnosis history.

---

### Single-Node Storage (local-path-provisioner)

**What:** All PVCs use k3s's `local-path-provisioner`, which stores data on the local node
filesystem. Once a PVC is created, the pod that owns it can only schedule on that specific
node. This is invisible in single-node clusters but causes pods to fail in multi-node clusters
when Kubernetes tries to schedule a pod on a node that doesn't have its PVC.

**Affected StatefulSets:** mariadb, redis, rabbitmq, zookeeper, solr, victoriametrics,
zeneventserver, zenhub, collectorredis, zope (PVC).

**Long-term fix:** Use a distributed storage class. Options:
- **Longhorn** (recommended for k3s): deploy with `kubectl apply -f https://raw.githubusercontent.com/longhorn/longhorn/...`
- **NFS:** provision an NFS server and use `nfs.csi.k8s.io` storage class
- **Cloud block storage:** AWS EBS, GCP Persistent Disk, Azure Disk (multi-attach not supported — must use node-affinity)

After migrating the storage class, existing PVC data must be migrated before switching.

---

### UDP NodePort for Syslog and SNMP Trap Reception

**What:** `zensyslog` and `zentrap` receive syslog (UDP 514) and SNMP traps (UDP 162).
NodePort Services can forward UDP, but in a multi-node cluster there is no way to guarantee
that external UDP traffic sent to a node IP reaches the pod on that specific node without
additional load balancer support.

**Risk:** Syslog and trap reception may silently fail if the pod is not on the same node as
the NodePort that receives the UDP packet.

**Long-term fix:** Use MetalLB to assign a dedicated VIP (virtual IP) to the syslog and
trap services. The VIP routes directly to the node running the pod, making UDP reception
reliable in multi-node clusters.

---

## Operational

### No Backup or Restore Procedure

There is no documented backup or restore procedure for PVC data. The k3s
`local-path-provisioner` uses `reclaimPolicy: Delete` — deleted PVCs are immediately
and permanently gone.

Recommended approach: periodic `mysqldump` for MariaDB, and `rsync` or volume snapshots
for other PVCs. This has not been implemented or tested.

---

### No Alerting on Pod Failures

If a Zenoss pod crashes and fails to restart (e.g., OOMKill, CrashLoopBackOff), there is
no alert. The cluster state must be checked manually with `kubectl get pods -n zenoss`.

Recommended approach: deploy kube-state-metrics + alerting (Alertmanager, or any
Prometheus-compatible alert receiver). VictoriaMetrics already exposes a Prometheus-
compatible API on port 8428 that can scrape kube-state-metrics.

---

### ZenHub Has No HA

ZenHub runs as a single-replica StatefulSet. It is the single gateway for all collector
and UI traffic to ZODB. If zenhub-0 crashes, collector daemons lose connectivity and may
queue or drop metrics until it restarts.

ZenHub HA in ControlCenter required Zenoss upstream changes that were never open-sourced.
The current architecture mirrors the CC single-instance model.

---

### ZEP Event Database Fills Over Time

ZEP stores events in the `zenoss_zep` MariaDB database. On active monitoring deployments,
this database grows continuously. There is no automated archive or purge policy configured
beyond ZEP's default in-application event aging (events age out of the UI but rows may
remain in the database).

For long-running deployments, configure ZEP event aging in the Zenoss UI (Infrastructure
→ Configuration → Event Management) and monitor MariaDB disk usage.

---

### No Horizontal Pod Autoscaling

All services run at fixed replica counts. There is no HPA configured. CPU- or
memory-based autoscaling for stateless services (zeneventd, zope, metricconsumer) would
require HPA manifests and appropriate resource metrics.

---

## Not Implemented

### Grafana or External Dashboarding

**Foundation is ready:** VictoriaMetrics exposes a full Prometheus-compatible API on
port 8428 (ClusterIP `victoriametrics.zenoss.svc.cluster.local:8428`). Any
Prometheus-compatible dashboarding tool (Grafana, Perses, Netdata, etc.) can connect
directly without additional infrastructure.

To expose VictoriaMetrics externally for a dashboarding tool running outside the cluster,
add a NodePort or Ingress to the `victoriametrics` Service.

A Grafana deployment with a VictoriaMetrics datasource and Zenoss metric dashboards (device
performance, event rates, ZenHub worker health) is the natural next step but has not been
implemented.

---

### Kubernetes Ingress

The current external access is via `zproxy` NodePort 30980 (HTTP only). A Kubernetes
Ingress with TLS termination would replace this. The `zproxy` Deployment does not need
modification — it already handles internal reverse proxy logic and can sit behind any
Ingress controller without changes.

---

### Remote Collector (Not End-to-End Validated)

The `collector/` manifests are written and apply cleanly, but the full remote collector
scenario — a collector running in a separate cluster or namespace, connecting to ZenHub in
the main cluster — has not been validated end-to-end with real device monitoring. The
architecture is correct; the gap is testing and documentation of the network access rules
required.

---

### Zenoss Reports

Zenoss's built-in report engine (graph reports, availability reports) has not been tested.
It depends on CentralQuery returning graph data, which in turn depends on VictoriaMetrics.
The metric pipeline is confirmed working for device graph queries; reports may work but
have not been validated.
