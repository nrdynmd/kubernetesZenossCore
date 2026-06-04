# Architecture Principles

## Purpose

This document defines the design goals and engineering principles that apply
to every tier of the Zenoss Core Kubernetes migration. All manifest decisions
should be evaluated against these principles. When a decision deviates from
a principle, the reason must be documented in the tier completion report.

---

## Design Goals

### 1. Scalability Without Over-Provisioning
Design every resource to scale up without requiring structural changes.
Deploy at the minimum viable replica count for the current environment.

In practice this means:
- StatefulSets for all stateful services, regardless of current replica count
- Anti-affinity rules on every pod spec - no effect at 1 replica, automatic
  spreading when scaled
- Headless services for all StatefulSets - works correctly at any replica count
- No hardcoded instance counts in config files where avoidable
- Resource requests sized to actual needs, limits set generously

Never make a configuration decision that requires rearchitecting to scale.
A replica count change should be the only action needed to scale a service.

### 2. Production-Grade From Day One
Every manifest is written as if it will run in production.
No shortcuts that require rework later.

In practice this means:
- PodDisruptionBudgets on every StatefulSet and Deployment
- RollingUpdate strategy on every StatefulSet
- Resource requests and limits on every container
- Readiness and liveness probes on every container
- terminationGracePeriodSeconds appropriate for each service
- Anti-affinity rules to prevent co-location of replicas

### 3. Standard Kubernetes Primitives
Use only standard Kubernetes resources. No custom operators, no Helm charts,
no external controllers. Raw manifests that any Kubernetes cluster can apply.

This ensures the migration knowledge is transferable to any Kubernetes
distribution or cloud provider without additional tooling dependencies.

### 4. Version Controlled Configuration
Every configuration decision lives in git. Nothing is configured manually
inside running containers.

The only exception is initial cluster bootstrapping (kubectl apply of
namespace and initial resources). After that, all changes go through:
  1. Edit the manifest file
  2. kubectl apply
  3. git commit

---

## Workload Type Decisions

### Use StatefulSet when:
- Service needs persistent storage that survives pod restarts
- Service requires stable network identity (hostname)
- Service is part of a cluster that uses peer discovery by hostname
- Service startup/shutdown order matters

Examples: MariaDB, Redis, RabbitMQ, Solr, ZooKeeper, HMaster, RegionServer

### Use Deployment when:
- Service is stateless or treats storage as ephemeral
- Any replica is interchangeable with any other
- No stable hostname required

Examples: Memcached, Memcached-Session, application daemons

### PVC Required when:
- Data must survive pod restarts (databases, message queues, search indexes)
- Log data must persist for audit or debugging purposes

### emptyDir appropriate when:
- Data is ephemeral by design (caches, temp files, pid files)
- Sharing data between initContainer and main container
- ControlCenter used tmp volume type

---

## Networking Principles

### Every exported service gets a ClusterIP Service
A pod's IP address changes on restart. Other pods must never connect
directly to pod IPs. Every service that accepts connections from other
pods gets a named ClusterIP Service.

DNS pattern: <service-name>.zenoss.svc.cluster.local:<port>

### Every StatefulSet gets a Headless Service
The headless service (clusterIP: None) provides stable per-pod DNS:
  <pod-name>.<headless-service-name>.zenoss.svc.cluster.local

Required for: ZooKeeper clustering, HBase inter-node, RabbitMQ Erlang clustering

### No hardcoded IPs anywhere
All inter-service references use ClusterDNS names from the zenoss-config
ConfigMap. The 127.0.0.1 addresses from ControlCenter's Context block
are replaced with real DNS names in global.conf and service configs.

### The controlplane_consumer endpoint is omitted
ControlCenter injected a serviced-controller agent into every container
that communicated on port 8444 for internal metrics. This is CC-specific
and has no Kubernetes equivalent. Services will log connection errors
for this endpoint but will continue to function normally.

---

## Image Selection Principles

### Prefer zenoss/core_6.3 when:
- Service contains Zenoss-specific Python code or ZenPacks
- Service reads from /opt/zenoss or requires ZENHOME environment
- No suitable official image exists for the service

### Prefer official Docker Hub image when:
- Service has no Zenoss-specific code (pure infrastructure)
- zenoss/core_6.3 image has PID 1 issues for this service
- Official image provides a cleaner, more maintainable solution

### Document every image deviation
When the official image is used instead of zenoss/core_6.3, document:
- Which service and why
- What was tried with the zenoss image
- What the specific failure mode was
- Why the official image resolves it

---

## Configuration Principles

### ConfigMap for non-sensitive configuration
All service endpoints, hostnames, ports, and rendered config files
live in the zenoss-config ConfigMap. 59 keys covering all services.

### Secrets for credentials
All passwords, tokens, and credentials live in zenoss-secrets.
Secrets are never committed to git (secrets.yaml is gitignored).
On cluster rebuild, apply secrets.yaml manually before any other resource.

### Config injection replaces ControlCenter templating
ControlCenter rendered config files at container startup using Go templates.
In Kubernetes this becomes one of:
1. Pre-rendered values in the ConfigMap (for static configs)
2. initContainer that writes config files to an emptyDir volume
3. Direct ConfigMap subPath mount at the config file path

### Changes take effect via rolling restart
After editing a ConfigMap:
  kubectl apply -f configmap.yaml
  kubectl rollout restart statefulset/<name> -n zenoss

---

## Collector Design Principles

### Every collector pod must mount global.conf from zenoss-collector-config

Collector daemons (zenping, zminion, zenpython, etc.) must mount their
`global.conf` from the `zenoss-collector-config` ConfigMap, **not** from the
platform `zenoss-config` ConfigMap. The collector ConfigMap overrides
`redis-host` and `redis-url` to point to `collectorredis` instead of the
central `redis`.

Failing to do this causes collector daemons to write all metrics (device
performance data and daemon health metrics) directly to central redis,
bypassing the per-collector `collectorredis` buffer. This breaks collector
isolation: the platform MetricShipper must then drain all collector metrics,
and the collector MetricShipper reads an empty queue.

**Required pattern in every collector pod spec:**

```yaml
volumes:
  - name: global-conf
    configMap:
      name: zenoss-collector-config
      items:
        - key: global.conf
          path: global.conf
```

The `zenoss-collector-config` ConfigMap contains a `global.conf` key with
the full global.conf content, differing from the platform version only in
the redis lines. The concrete in-cluster implementation is in
`collector/configmap-collector.yaml`. For a remote collector template
with placeholder values, see `configmap-collector-example.yaml`.

```
redis-host collectorredis.zenoss.svc.cluster.local
redis-port 6379
redis-url redis://collectorredis.zenoss.svc.cluster.local:6379/0/metrics
```

### Collector metric pipeline isolation

Each collector host has its own redis buffer (`collectorredis`) and its own
MetricShipper instance. This isolates collector metric queuing from the
platform tier and allows each collector to scale independently.

The intended data path is:

```
collector daemon → collectorredis (metrics list)
                       ↓
              MetricShipper(collector)
                       ↓
               MetricConsumer (WebSocket)
                       ↓
              opentsdb-proxy → VictoriaMetrics
```

The platform MetricShipper reads only from central redis (platform daemon
health metrics). The two pipelines never share a queue.

---

## Startup Ordering Principles

### initContainers implement all prereqs
Every ControlCenter Prereq becomes a Kubernetes initContainer.
The main container does not start until all initContainers succeed.

### Dependency chain must be explicit
Each service's initContainers check actual service health, not just
DNS resolution. A service being DNS-resolvable does not mean it is ready.

Standard health check patterns:
- MariaDB: mysql -u root -h host -e 'select 1'
- Redis: redis-cli -h host ping
- ZooKeeper: echo stats | nc host 2181 | grep Zookeeper
- RabbitMQ: rabbitmq-diagnostics check_port_connectivity
- HMaster: wget http://hmaster:61000/status/cluster

### Never assume a service is ready based on pod status
A pod showing 1/1 Running means its readiness probe passed.
Use the readiness probe as the signal, not pod status alone.

---

## Observability Principles

### Log to stdout/stderr
All containers must log to stdout/stderr so kubectl logs works.
Services that log to files should either:
1. Be configured to log to /dev/stdout
2. Have a sidecar or supervisord configured to tail files to stdout

### Readiness probes gate traffic
No service receives traffic until its readiness probe passes.
The readiness probe uses the same check as the ControlCenter health check
where possible, ensuring behavioral equivalence.

### Liveness probes restart truly broken services
Liveness probe timing is more generous than readiness.
initialDelaySeconds for liveness is always >= initialDelaySeconds for readiness.
failureThreshold for liveness is always <= failureThreshold for readiness.

---

## ControlCenter to Kubernetes Translation Reference

| ControlCenter Concept | Kubernetes Equivalent |
|---|---|
| Services[] hierarchy | Deployments/StatefulSets in namespace |
| ImageID | spec.containers[].image |
| Command | spec.containers[].command |
| RunAs | spec.securityContext.runAsUser |
| Endpoints (export) | Service (ClusterIP) |
| Endpoints (import) | ClusterDNS reference |
| Volumes (persistent) | volumeClaimTemplates |
| Volumes (tmp) | emptyDir |
| ConfigFiles | ConfigMap subPath mount |
| Context variables | ConfigMap keys |
| Prereqs | initContainers |
| HealthChecks | readinessProbe + livenessProbe |
| RAMCommitment | resources.requests.memory |
| CPUCommitment | resources.requests.cpu |
| Instances.Min/Max | replicas + HPA |
| StartLevel | initContainer ordering |
| Launch: manual | replicas: 0 |
| controlplane_consumer | Omitted (CC-specific) |

---

## Services Inventory

Complete list of every deployed service, its manifest, and workload type.

### Infrastructure Tier (`infrastructure/`)

| Service | Manifest | Type | Image | Ports |
|---|---|---|---|---|
| MariaDB | mariadb.yaml | StatefulSet | zenoss/core_6.3:6.3.2_1 | 3306 |
| Redis | redis.yaml | StatefulSet | zenoss/core_6.3:6.3.2_1 | 6379 |
| RabbitMQ | rabbitmq.yaml | StatefulSet | rabbitmq:3-management | 5672, 15672 |
| Memcached | memcached.yaml | Deployment | memcached:1.6-alpine | 11211 |
| Memcached-Session | memcached.yaml | Deployment | memcached:1.6-alpine | 11211 |
| ZooKeeper | zookeeper.yaml | StatefulSet | zookeeper:3.8 | 2181 |
| Solr | solr.yaml | StatefulSet | solr:6.6 | 8983 |
| VictoriaMetrics | victoriametrics.yaml | StatefulSet | victoriametrics/victoria-metrics:v1.101.0 | 4242, 8428 |
| opentsdb-proxy | opentsdb-proxy.yaml | Deployment | python:3.11-slim | 4242 |

### Platform Tier (`platform/`)

| Service | Manifest | Type | Image | Ports |
|---|---|---|---|---|
| zeneventserver (ZEP) | zeneventserver.yaml | StatefulSet | zenoss/core_6.3:6.3.2_1 | 8084 |
| zeneventd | zeneventd.yaml | Deployment | zenoss/core_6.3:6.3.2_1 | — |
| zenhub | zenhub.yaml | StatefulSet | zenoss/core_6.3:6.3.2_1 | 8789, 8081 |
| zenhubworker | zenhubworker.yaml | StatefulSet | zenoss/core_6.3:6.3.2_1 | — |
| zenjobs | zenjobs.yaml | Deployment | zenoss/core_6.3:6.3.2_1 | — |
| zenactiond | zenactiond.yaml | Deployment | zenoss/core_6.3:6.3.2_1 | — |
| zope | zope.yaml | Deployment | zenoss/core_6.3:6.3.2_1 | 9080 |
| MetricConsumer | metricconsumer.yaml | Deployment | zenoss/core_6.3:6.3.2_1 | 8443 |
| CentralQuery | centralquery.yaml | Deployment | zenoss/core_6.3:6.3.2_1 | 8888 |
| MetricShipper | metricshipper.yaml | Deployment | zenoss/core_6.3:6.3.2_1 | — |
| zproxy | zproxy.yaml | Deployment | zenoss/core_6.3:6.3.2_1 | 8080 (NodePort 30980) |

### Collector Tier (`collector/`)

| Service | Manifest | Type | Image | Notes |
|---|---|---|---|---|
| collectorredis | collectorredis.yaml | StatefulSet | zenoss/core_6.3:6.3.2_1 | Per-collector metric buffer |
| MetricShipper(collector) | metricshipper.yaml | Deployment | zenoss/core_6.3:6.3.2_1 | Drains collectorredis |
| zenping | zenping.yaml | Deployment | zenoss/core_6.3:6.3.2_1 | ICMP ping collector |

---

## Known Gotchas

### catalog-reindex initContainer — fail-fast on empty catalog

`zope.yaml` includes a `catalog-reindex` initContainer that runs after
`ensure-solr-collection`. It checks the Solr document count and behaves
differently depending on cluster state:

| State | Behavior |
|---|---|
| `numFound > 0` | Skip — normal pod restart, catalog is populated |
| `numFound == 0`, `.configured` absent | Fresh install — reindex silently, exit 0 |
| `numFound == 0`, `.configured` present | **exit 1** — data loss detected, Zope blocked |

The `.configured` flag is at `/opt/zenoss/var/.configured` on the `zope-var` PVC.
It is written by Zope after the first successful startup completes initial
configuration. Its presence indicates this is an existing deployment that
has previously been configured.

**When Zope is blocked (initContainer exits 1):**

This happens when Solr catalog data is lost — for example after the
`zenoss_model` Solr collection is deleted and recreated (e.g., to fix a
stale shard IP), or after Solr PVC loss. The catalog must be rebuilt
manually before Zope will start.

**Recovery procedure:**

```bash
# 1. Run the reindex (this exec will be rejected until the pod is running —
#    use a different zope pod or a debug container if needed):
kubectl exec -n zenoss deployment/zope -- /bin/bash -c \
  "export PATH=\$PATH:/opt/zenoss/bin && \
   zencatalog run --createcatalog --forceindex --workers 2"

# 2. Restart zope so the initContainer re-runs and exits 0:
kubectl rollout restart deployment/zope -n zenoss
```

If the zope pod is stuck in the `catalog-reindex` initContainer (exit 1),
the exec above will fail because no container is Running. In that case,
exec the reindex from another pod that has the Zenoss image and mounts
the same ZODB config (e.g., `zenhub-0`), or use `kubectl debug` to attach
an ephemeral container to the blocked pod.

**Why fail-fast instead of auto-reindex:**

An empty catalog on an existing deployment is a symptom, not a root cause.
Auto-reindexing would hide the underlying event (collection deletion, PVC
loss) without surfacing it to the operator. Blocking startup forces
investigation before Zope serves traffic with a potentially incomplete
catalog.

### PersistentVolumeClaim storage — single-node only (k3s local-path-provisioner)

All PVCs in this deployment are provisioned by the k3s `local-path-provisioner`
storage class. Local-path creates PVC data directories on the filesystem of the
node where the pod first schedules. This has two consequences:

1. **Node-local binding** — once a PVC is created, the pod that owns it can only
   schedule on the node where the data directory lives. StatefulSet pods are
   effectively pinned to one node for the lifetime of the PVC.

2. **No replication** — local-path storage has no redundancy. A node failure is
   a data loss event for all stateful services.

**Affected StatefulSets** (all have `volumeClaimTemplates`):
`mariadb`, `redis`, `rabbitmq`, `zookeeper`, `solr`, `victoriametrics`,
`collectorredis`, `zenhub` (ZODB cache), `zeneventserver` (ZEP index),
`zenjobs` (job state), and the `zope-var` PVC used by the `zope` Deployment.

**This deployment is designed for single-node k3s clusters.** The anti-affinity
rules and rolling update strategies are production-grade and work correctly at
scale, but multi-node scheduling of stateful pods requires distributed storage.

**Distributed storage options for multi-node deployments:**

| Option | Notes |
|---|---|
| [Longhorn](https://longhorn.io/) | Recommended for k3s — lightweight, built-in block replication, same `storageClassName` swap |
| NFS with a shared storage class | Simplest operationally; NFS server is a SPOF; suits read-heavy workloads |
| Cloud block storage (EBS, GCE PD, Azure Disk) | Node-local like local-path; requires pod affinity rules to co-locate pod and disk |

To migrate from local-path to Longhorn (or any other provisioner), update the
`storageClassName` in each `volumeClaimTemplate`. Existing PVC data must be
migrated manually (snapshot → restore, or backup/restore via Velero).

### Solr SOLR_HOST — must be set to stable StatefulSet DNS name

Without `SOLR_HOST` set, Solr auto-detects its hostname using
`InetAddress.getLocalHost()`, which returns the ephemeral pod IP. Solr
registers this IP as its `node_name` in ZooKeeper (`/live_nodes` and
`/collections/<name>/state.json`). On every pod restart the IP changes,
leaving `state.json` pointing to a dead IP while the new `live_nodes`
entry uses the new IP — mismatch causes the shard to be permanently DOWN
from ZooKeeper's perspective. Queries to the collection return no results.

**The fix** — set `SOLR_HOST` to the stable StatefulSet headless DNS name
using the Kubernetes Downward API:

```yaml
- name: POD_NAME
  valueFrom:
    fieldRef:
      fieldPath: metadata.name
- name: SOLR_HOST
  value: "$(POD_NAME).solr-headless.zenoss.svc.cluster.local"
```

The `bin/solr` startup script passes `SOLR_HOST` as `-Dhost=<value>` to the
JVM. The StatefulSet headless DNS name (`solr-0.solr-headless.zenoss.svc.cluster.local`)
is stable across pod restarts — DNS always resolves to the current pod IP.
ZooKeeper state.json and live_nodes stay consistent.

**Recovery after IP mismatch has occurred:**

```bash
# Delete the stale collection (loses catalog data — triggers catalog-reindex on next Zope start):
kubectl exec -n zenoss solr-0 -- curl -sf \
  "http://localhost:8983/solr/admin/collections?action=DELETE&name=zenoss_model&wt=json"

# Re-create with the DNS-based node name (requires SOLR_HOST fix to be applied first):
kubectl exec -n zenoss solr-0 -- curl -sf \
  "http://localhost:8983/solr/admin/collections?action=CREATE&name=zenoss_model&numShards=1&replicationFactor=1&collection.configName=zenoss_model&wt=json"

# Zope's catalog-reindex initContainer will automatically reindex on next startup.
# On a fresh install (.configured absent) this is automatic.
# On an existing deployment (.configured present) the initContainer exits 1 —
# see the catalog-reindex gotcha above for recovery.
```

### zensyslog/zentrap UDP NodePort — single-node only

`zensyslog` (UDP 514) and `zentrap` (UDP 162) are exposed via Kubernetes
NodePort Services (30514 UDP and 30162 UDP respectively). NodePort works
correctly on a single-node cluster because all traffic lands on the one
node and is forwarded to the pod.

**Multi-node clusters:** NodePort UDP has a fundamental limitation — a
client sending to the NodePort of node A may have its packet forwarded by
kube-proxy to a pod running on node B, which causes NAT issues with UDP
(no reliable return path). In practice, network devices sending syslog or
SNMP traps to a specific node IP will work if that node runs the pod, but
the assignment is not guaranteed under scheduling.

**Fix path:** Use a LoadBalancer Service with a stable VIP:
- [MetalLB](https://metallb.universe.tf/) for bare-metal/on-prem clusters
- Cloud provider LoadBalancer for EKS/GKE/AKS (native UDP LB support)
- An external hardware load balancer with UDP support

Until a LoadBalancer is in place, pin `zensyslog` and `zentrap` pods to a
specific node using `nodeSelector` or `nodeName`, and direct network devices
to that node's IP. This makes the NodePort approach reliable for a known
single node.

### StatefulSet PVC retention — explicit `whenDeleted: Delete` for dev/test teardown

Kubernetes StatefulSets default to `whenDeleted: Retain` for
`persistentVolumeClaimRetentionPolicy`. Without an explicit policy, PVCs
survive StatefulSet deletion — they are not deleted when the StatefulSet is
deleted, only when the PVC object itself is deleted.

All StatefulSets in this repo carry an explicit policy:

```yaml
persistentVolumeClaimRetentionPolicy:
  whenDeleted: Delete   # dev/test: namespace deletion fully cleans up data
  whenScaled: Retain    # scale-down does not destroy data
```

`whenDeleted: Delete` means that when `kubectl delete namespace zenoss` is
run, all StatefulSet PVCs are deleted as part of the cascade — the
local-path-provisioner then removes the backing hostPath directory.
This gives a fully clean slate for the next `kubectl apply`, with no
leftover PVC data from a previous deployment.

**Production deployments:** Change `whenDeleted` to `Retain` on any
StatefulSet that holds data you want to survive accidental namespace
deletion (especially `mariadb`, `victoriametrics`, and `zope-var`).
`whenDeleted: Delete` is appropriate only when data loss on teardown is
acceptable — i.e., local dev and CI environments.
