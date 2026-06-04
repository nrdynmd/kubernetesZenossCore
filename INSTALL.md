# Installation Guide

Step-by-step installation of Zenoss Core 6.3.2 on Kubernetes.

---

## Prerequisites

### Hardware

| Resource | Single-device test | Notes |
|---|---|---|
| RAM | 8 GB minimum | 16 GB recommended |
| CPU | 4 cores minimum | 8 vCPU recommended |
| Disk | 100 GB SSD | SSD strongly preferred — MariaDB and Solr are I/O sensitive |

> **Production deployments monitoring hundreds or thousands of devices require significantly
> more resources.** zenhub ZODB cache, zope per-request memory, and collector daemons
> (zenperfsnmp, zenprocess, zenping) all scale with device count. Plan for 16–32 GB RAM
> and 8+ cores at scale. See [README.md](README.md) for context.

### Software

- **OS:** Ubuntu 22.04 LTS recommended. Any Linux distribution supported by k3s will work.
- **k3s:** Single-binary Kubernetes distribution. Install with:

  ```bash
  curl -sfL https://get.k3s.io | sh -
  ```

  After install, verify the node is Ready:

  ```bash
  sudo kubectl get nodes
  # NAME   STATUS   ROLES                  AGE   VERSION
  # host   Ready    control-plane,master   ...   v1.29.x+k3s1
  ```

- **kubectl access:** k3s writes its kubeconfig to `/etc/rancher/k3s/k3s.yaml`.
  Export it for your session:

  ```bash
  export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
  ```

  To make this permanent, add it to your shell profile (`~/.bashrc` or `~/.zshrc`).

- **Docker:** Optional. Only needed if you want to verify images or restore from a saved
  image archive. Not required for a normal installation.

### Pull Access

All images used in this deployment are publicly available on Docker Hub. No registry
credentials are required. k3s pulls images automatically when manifests are applied.

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/nrdynmd/kubernetesZenossCore.git
cd kubernetesZenossCore
```

### 2. Create the Namespace

```bash
kubectl apply -f namespace.yaml
```

### 3. Configure Secrets

```bash
cp secrets.yaml.example secrets.yaml
```

Edit `secrets.yaml`. The example file contains the well-known Zenoss Core 6.3.2 default
credentials from the ControlCenter deployment template. These are safe for local testing.
**Change all values before any network-exposed deployment.**

Key fields to change for production:

| Key | Default | Purpose |
|---|---|---|
| `ZENOSS_ADMIN_PASSWORD` | `zenoss` | Zenoss UI admin account |
| `AMQP_PASSWORD` | `zenoss` | RabbitMQ broker |
| `MARIADB_MODEL_PASSWORD` | `zenoss` | MariaDB zenoss user |
| `ZEP_DB_PASSWORD` | `zenoss` | MariaDB ZEP database user |
| `ZODB_PASSWORD` | `zenoss` | RelStorage ZODB connection |

> All credential values in `configmap.yaml` must match the corresponding `secrets.yaml`
> values. If you change a password in `secrets.yaml`, update the matching entry in
> `configmap.yaml` as well, then reapply both.
>
> **Note**: Zenoss Core 6.3.2 reads credentials directly from global.conf, a plaintext
> configuration file. The passwords in configmap.yaml are therefore stored in plain text.
> This matches the original ControlCenter deployment model where global.conf was also
> plaintext. For production deployments, restrict access to the ConfigMap via Kubernetes
> RBAC. See [KNOWN-GAPS.md](KNOWN-GAPS.md) for the long-term fix.

### 4. Apply ConfigMap

```bash
kubectl apply -f configmap.yaml
```

> Read the `IMPORTANT` comment at the top of `configmap.yaml` — it documents the default
> credential values and the fields that must be kept in sync with `secrets.yaml`.

### 5. Apply Secrets

```bash
kubectl apply -f secrets.yaml
```

`secrets.yaml` is gitignored and must be applied manually every time. It is never
committed to the repository.

### 6. Apply Collector ConfigMap

```bash
kubectl apply -f collector/configmap-collector.yaml
```

This is the in-cluster collector configuration. It must be applied before the collector
tier, but can be applied now so it is available when needed.

### 7. Deploy Infrastructure Tier

```bash
kubectl apply -f infrastructure/
```

Wait for all infrastructure pods to reach `1/1 Running`:

```bash
kubectl get pods -n zenoss -l tier=infrastructure --watch
```

Expected: 8 pods Running in 2–3 minutes. RabbitMQ may show `RESTARTS: 1` — this is
expected. See [infrastructure/OPERATIONS.md](infrastructure/OPERATIONS.md) for details.

**Validate before continuing:**

```bash
# MariaDB
kubectl exec -n zenoss statefulset/mariadb -- mysqladmin ping
# → mysqld is alive

# Redis
kubectl exec -n zenoss statefulset/redis -- redis-cli ping
# → PONG

# RabbitMQ
kubectl exec -n zenoss statefulset/rabbitmq -- rabbitmq-diagnostics check_port_connectivity
# → Successfully connected to ports 5672, 15672, 15692, 44001

# ZooKeeper
kubectl exec -n zenoss statefulset/zookeeper -- sh -c "echo ruok | nc localhost 2181"
# → imok
```

### 8. Deploy Platform Tier

```bash
kubectl apply -f platform/
```

First boot is significantly longer than subsequent restarts. See
[First Boot Sequence](#first-boot-sequence) below for what to expect.

Watch all pods come up:

```bash
kubectl get pods -n zenoss --watch
```

On first boot: allow **~4 minutes** for all pods to reach `1/1 Running`. Subsequent
restarts take 2–3 minutes.

**Do not proceed to the collector tier until zope is `1/1 Running`.**

### 9. Deploy Collector Tier

```bash
kubectl apply -f collector/
```

Wait for collector pods to reach Running:

```bash
kubectl get pods -n zenoss -l tier=collector --watch
```

---

## First Boot Sequence

What happens the first time you apply the platform tier, and why it takes ~4 minutes.

### Dependency Chain

```
mariadb starts
  └─ db-bootstrap initContainer: copies pre-built /var/lib/mysql from image to PVC
  │   zenoss/core_6.3:6.3.2_1 ships fully initialized databases:
  │     zodb — full ZODB object hierarchy, 13 ZenPacks registered, admin user
  │     zenoss_zep — ZEP event tables
  │     zodb_session — session store
  └─ readiness probe: mysqladmin ping — passes ~30 sec after start

zope initContainers run in order:
  ├─ fix-permissions      — chowns /opt/zenoss/var to uid 1337
  ├─ wait-for-mariadb     — polls mariadb headless DNS until pingable
  ├─ ensure-solr-collection — creates zenoss_model Solr collection if absent
  │    └─ Phase 2: waits for SolrCloud shard leader election before proceeding
  └─ catalog-reindex      — detects empty Solr catalog, runs zencatalog (~80 sec)
       └─ indexes ~6,838 objects (Solr index is separate from MariaDB data)
       └─ exits 0 → zope main container starts
```

### Per-Stage Timing

| Stage | Duration | What's Happening |
|---|---|---|
| Infrastructure pods start | ~1 min | MariaDB, Redis, RabbitMQ, Solr, ZK reaching Running |
| MariaDB db-bootstrap | ~15 sec | Copies pre-built data from image to PVC (first start only) |
| MariaDB ready | ~30 sec | mysqladmin ping passes — ZODB pre-built, no zenbuild needed |
| ensure-solr-collection | ~30 sec | Creates zenoss_model collection; waits for shard leader election |
| catalog-reindex | ~80 sec | `zencatalog run --createcatalog --forceindex --workers 2` |
| Zope main container | ~1 min | runzope initializes, ZenHub workers connect |
| **Total (first boot)** | **~4 min** | |

### ZenPacks on Fresh Install

The `zenoss/core_6.3:6.3.2_1` image ships 13 ZenPacks pre-installed in ZODB:

ApacheMonitor 2.1.4, Dashboard 1.3.3, DeviceSearch 1.2.3, HttpMonitor 3.0.4,
LinuxMonitor 2.3.2, Microsoft.Windows 2.9.2, MySqlMonitor 3.1.0, NtpMonitor 3.0.0,
PythonCollector 1.10.1, WBEM 2.1.0, ZenJMX 3.12.1, ZenMail 5.1.0, ZenPackLib 2.1.1.

These are immediately available in the UI under Advanced → ZenPacks after first boot.
No installation step is required.

### Monitoring First Boot

Watch zope's initContainers as they run:

```bash
# See which initContainer is currently running
# STATUS column shows Init:N/4 — maps to: fix-permissions, wait-for-mariadb,
# ensure-solr-collection, catalog-reindex
kubectl get pod -n zenoss -l app.kubernetes.io/name=zope

# Stream ensure-solr-collection logs
kubectl logs -n zenoss -l app.kubernetes.io/name=zope -c ensure-solr-collection --follow

# Stream catalog-reindex logs (most of the first-boot wait time is here)
kubectl logs -n zenoss -l app.kubernetes.io/name=zope -c catalog-reindex --follow
```

For a technical deep-dive into initContainer internals, mariadb startup, expected log
patterns, and diagnosis of stalls, see
[platform/OPERATIONS.md — Fresh Install Boot Sequence](platform/OPERATIONS.md).

### Subsequent Restarts

On restart:

- `fix-permissions` runs (fast, busybox chown)
- `wait-for-mariadb` pings mariadb — ready within seconds (data already on PVC)
- `ensure-solr-collection` finds `zenoss_model` exists, Phase 2 waits ~5–15 sec for Solr
  shard leader election, exits
- `catalog-reindex` finds `numFound > 0`, exits immediately
- Total: 2–3 minutes for all pods to reach Running

---

## Accessing the UI

### Find Your Node IP

```bash
kubectl get nodes -o wide
# INTERNAL-IP column is the IP to use for NodePort access
```

### Open the UI

```bash
# Verify the proxy is responding
curl -s -o /dev/null -w "%{http_code}" http://<node-ip>:30980/zport/dmd
# Expected: 302 (redirect to login page)
```

### Setup Wizard (Fresh Install)

On a fresh install, the Zenoss setup wizard appears after your first successful login. This
is expected — the wizard runs once to complete initial configuration. Work through it to set
the admin password and any site preferences before proceeding to validation.

---

## Post-Install Validation

### Pod Status

```bash
kubectl get pods -n zenoss -L tier
```

All pods should be `1/1 Running`. Expected count: 9 infrastructure + 12 platform + collector
pods (varies by collector daemons deployed).

### ZEP Heartbeat

```bash
kubectl exec -n zenoss zeneventserver-0 -- \
  curl -sf http://localhost:8084/zeneventserver/api/1.0/heartbeats
```

Expected: JSON response listing registered daemons (zenactiond, zeneventd, zenhub).

### UI HTTP Check

```bash
curl -s -o /dev/null -w "%{http_code}" http://<node-ip>:30980/zport/dmd
# Expected: 302
```

### Metrics Pipeline

```bash
kubectl exec -n zenoss statefulset/victoriametrics -- \
  wget -qO- http://localhost:8428/metrics | grep vm_rows_inserted_total
# Expected: vm_rows_inserted_total{type="opentsdb"} > 0 after ~5 minutes
```

### ZODB Integrity (optional)

```bash
kubectl exec -n zenoss deployment/zope -- /bin/bash -c "
  export PATH=\$PATH:/opt/zenoss/bin ZENHOME=/opt/zenoss
  findposkeyerror -f
  zenrelationscan -f
  echo y | zencatalogscan -f
"
```

All three commands should report 0 errors.

---

## Troubleshooting

### zope stuck in initContainers

Check which initContainer is running and stream its logs:

```bash
kubectl describe pod -n zenoss -l app.kubernetes.io/name=zope | grep -A5 "Init Containers:"
kubectl logs -n zenoss -l app.kubernetes.io/name=zope -c fix-permissions
kubectl logs -n zenoss -l app.kubernetes.io/name=zope -c wait-for-mariadb --follow
kubectl logs -n zenoss -l app.kubernetes.io/name=zope -c zodb-init --follow
kubectl logs -n zenoss -l app.kubernetes.io/name=zope -c ensure-solr-collection --follow
kubectl logs -n zenoss -l app.kubernetes.io/name=zope -c catalog-reindex --follow
```

If `catalog-reindex` exits with error on an existing deployment, the Solr catalog was lost.
See [platform/OPERATIONS.md](platform/OPERATIONS.md) — Solr Catalog Recovery.

### Devices Not Visible in UI

The Solr catalog may be empty or stale. See platform/OPERATIONS.md — Solr Catalog Recovery
for the recovery procedure.

### Metrics Not Graphing

```bash
# Check MetricShipper is consuming from Redis
kubectl logs -n zenoss -l app.kubernetes.io/name=metricshipper --tail=20

# Check opentsdb-proxy is running and passing data
kubectl logs -n zenoss -l app.kubernetes.io/name=opentsdb-proxy --tail=20

# Check VictoriaMetrics ingestion counter
kubectl exec -n zenoss statefulset/victoriametrics -- \
  wget -qO- http://localhost:8428/metrics | grep vm_rows_inserted_total
```

### Collector Not Connecting to ZenHub

Check `ZENHUB_HOST` in `collector/configmap-collector.yaml`. It must be the cluster node IP
(not localhost) when the collector runs inside the same cluster:

```bash
kubectl get configmap -n zenoss zenoss-collector-config -o yaml | grep zenhub
```

For in-cluster collectors, `zenhub-host` should be `zenhub.zenoss.svc.cluster.local`.

### Daemon Logs Not in kubectl logs

Most Zenoss daemons write logs to `/opt/zenoss/log/<daemon>.log`, not to stdout.
Read them with:

```bash
kubectl exec -n zenoss zenhub-0 -- tail -50 /opt/zenoss/log/zenhub.log
kubectl exec -n zenoss deployment/zope -- tail -50 /opt/zenoss/log/event.log
```

---

## Upgrading

### Manifest Changes

Edit the target YAML file and reapply:

```bash
kubectl apply -f infrastructure/mariadb.yaml
```

For StatefulSets with `updateStrategy: RollingUpdate`, the pod restarts automatically.
For Deployments, `kubectl apply` triggers a rolling update.

### ConfigMap Changes

ConfigMap changes do not automatically restart pods. After applying a changed ConfigMap:

```bash
kubectl apply -f configmap.yaml
kubectl rollout restart deployment/<name> -n zenoss
# Or for StatefulSets:
kubectl rollout restart statefulset/<name> -n zenoss
```

### Data Safety

**Never delete a StatefulSet or PVC without first backing up the data.**

The k3s `local-path-provisioner` uses `reclaimPolicy: Delete` — when a PVC is deleted,
the underlying data directory is deleted immediately. There is no recycle bin.

Stateful data lives in:

| PVC | Service | Data |
|---|---|---|
| `data-mariadb-0` | MariaDB | ZODB, ZEP events, session data |
| `data-zeneventserver-0` | ZEP | Lucene event index |
| `data-solr-0` | Solr | Model catalog (recoverable via reindex) |
| `data-victoriametrics-0` | VictoriaMetrics | Time-series metrics |
| `zope-var` | Zope | ZenPacks, var directory |

Solr data is recoverable via `zencatalog run --createcatalog --forceindex`. All others
require a backup to restore.

### Full Clean-Slate Reset (Dev/Test)

To completely tear down the namespace and start fresh — deleting all pods,
services, and PVC data:

```bash
kubectl delete namespace zenoss
# Wait for all PVs to be fully deleted before redeploying:
kubectl get pv --watch   # all zenoss PVs should disappear (reclaimPolicy: Delete)
# Then redeploy:
kubectl apply -f namespace.yaml
kubectl apply -f configmap.yaml
kubectl apply -f secrets.yaml
kubectl apply -f infrastructure/
kubectl apply -f platform/
kubectl apply -f collector/
```

**Warning: This destroys all data** — ZODB device/configuration data, metrics
history in VictoriaMetrics, event history in ZEP, and Solr model catalog.
The next boot will run as a fresh install (setup wizard on first login).

This works because all StatefulSets carry `persistentVolumeClaimRetentionPolicy:
whenDeleted: Delete`. On namespace deletion, Kubernetes deletes the StatefulSet,
which cascades to delete the PVCs, which triggers the local-path-provisioner
to remove the backing hostPath directories.

**Production deployments:** Change `whenDeleted` to `Retain` to prevent data
loss on accidental namespace deletion. With `Retain`, PVCs survive StatefulSet
and namespace deletion and must be deleted manually.
