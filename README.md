# Zenoss Core 6.3.2 — Kubernetes Migration

A Kubernetes learning exercise: porting [Zenoss Core](https://sourceforge.net/projects/zenoss/)
6.3.2 from its native ControlCenter orchestrator to standard Kubernetes manifests — no Helm,
no operators, no custom controllers.

> **Note:** `zenoss/core_6.6:6.6.0_1` is the latest available image on Docker Hub but was
> found to have a Python 2.7 C extension compatibility issue at runtime. This deployment
> uses `zenoss/core_6.3:6.3.2_1`. See [MIGRATION-JOURNEY.md](MIGRATION-JOURNEY.md) for details.

---

## What This Is

Zenoss Core is an open-source IT monitoring platform. Its original deployment uses
ControlCenter (CC), a proprietary Docker-based orchestrator that is end-of-life and requires
a specific old version of Docker to run. This repository is a complete translation of the CC
service manifest into standard Kubernetes resources: StatefulSets, Deployments, ConfigMaps,
Secrets, Services, initContainers, readiness probes — the full set of primitives.

**The goal was to understand how a real-world. legacy , multi-service application maps to Kubernetes** -
not to produce a supported distribution or a drop-in replacement for ControlCenter. Zenoss Core
was a natural subject: with over a decade of experience running and operating it, migrating
something familiar into unfamiliar territory made for a tangible, meaningful study. The
application has genuine complexity - 25+ interdependent services, multiple data pipelines, a mix
of stateful and stateless workloads, strict startup ordering dependencies, and a legacy
architecture that predates container-native patterns. That complexity is what makes it
interesting.

**What works:** core monitoring functionality is operational. Device discovery, event
processing, performance metric collection and graphing, and collector daemons all function.
The full metric pipeline (collector → Redis → MetricShipper → MetricConsumer → VictoriaMetrics
→ CentralQuery → UI) is validated end-to-end. ZEP heartbeats, ZODB integrity, and Solr catalog
are confirmed clean on fresh installs.

**What has gaps:** ZenPack installation requires a custom image build (not supported in
running pods), the ControlCenter UI Advanced tab does not show services but displays top-level
graphs, there is no TLS, job logs are not shared between pods, and default credentials are
well-known defaults. See [KNOWN-GAPS.md](KNOWN-GAPS.md) for the full list with workarounds and
long-term fix paths.

**What was learned:** startup ordering in Kubernetes is a first-class problem, silent data
pipeline failures are the hardest bugs, and replacing four HBase/OpenTSDB services with a
single VictoriaMetrics binary was the right call. See [MIGRATION-JOURNEY.md](MIGRATION-JOURNEY.md)
for the full narrative.

The migration replaces the HBase + OpenTSDB metrics storage stack with
[VictoriaMetrics](https://victoriametrics.com/), a modern single-binary time-series database
that speaks the OpenTSDB protocol natively. All other services use the original
`zenoss/core_6.3:6.3.2_1` Docker image. VictoriaMetrics also exposes a Prometheus-compatible
API on port 8428, making it straightforward to connect Grafana or any other Prometheus-compatible
**dashboarding tool** alongside the native Zenoss UI.

---

## Cluster Requirements

| Resource | Minimum | Tested On |
|---|---|---|
| RAM | 8 GB | 16 GB |
| CPU | 4 cores | 8 vCPU |
| Disk | 100 GB | 320 GB SSD |
| Kubernetes | 1.24+ | k3s (single node) |
| Namespace | `zenoss` | — |

Observed steady-state usage across all 33 pods: ~4.7 GiB RAM, ~526m CPU. The 8 GB / 4-core
minimum accounts for k3s system overhead and first-boot burst (db-bootstrap, catalog-reindex)
which can briefly peak significantly higher than steady-state.

> **Single-device test environment only.** The 8 GB / 4-core figure reflects a deployment
> monitoring one device. Real deployments monitoring hundreds or thousands of devices will
> require significantly more resources — particularly zenhub (ZODB cache grows with device
> count), zope (per-request memory scales with model size), and collector daemons
> (zenperfsnmp, zenprocess, zenping each maintain per-device state). Plan for 16–32 GB RAM
> and 8+ cores for production deployments at scale.

All services run in the `zenoss` namespace on a single node. The anti-affinity
rules on every pod spec are production-grade — scaling any Deployment to multiple
replicas will spread pods across nodes automatically.

> **Single-node storage limitation:** All PVCs use the k3s `local-path-provisioner`,
> which stores data on the local node filesystem. Stateful pods (MariaDB, Redis,
> RabbitMQ, ZooKeeper, Solr, VictoriaMetrics, and others) are effectively pinned
> to the node where their PVC was first created. **Multi-node deployments require
> a distributed storage solution** — see [ARCHITECTURE-PRINCIPLES.md](ARCHITECTURE-PRINCIPLES.md)
> Known Gotchas for options (Longhorn, NFS, cloud block storage).

---

## Architecture

Three tiers, deployed in dependency order:

```
infrastructure/    # Databases, queues, search, metrics storage
platform/          # Zenoss application services + UI
collector/         # Metric collection agents (one set per collector host)
```

### Infrastructure Tier

| Service | Image | Role |
|---|---|---|
| MariaDB | zenoss/core_6.3:6.3.2_1 | ZODB (object store) + ZEP (events) databases |
| Redis | zenoss/core_6.3:6.3.2_1 | Platform daemon metric buffer |
| RabbitMQ | rabbitmq:3-management | Event message bus |
| Memcached | memcached:1.6-alpine | ZODB object cache |
| Memcached-Session | memcached:1.6-alpine | Zope session cache |
| ZooKeeper | zookeeper:3.8 | Solr SolrCloud coordination |
| Solr | solr:6.6 | Zenoss model catalog (full-text search) |
| VictoriaMetrics | victoriametrics/victoria-metrics:v1.101.0 | Time-series metrics storage |
| opentsdb-proxy | python:3.11-slim | OpenTSDB protocol shim for VictoriaMetrics |

### Platform Tier

| Service | Role |
|---|---|
| zeneventserver (ZEP) | Event processing engine (Lucene-backed) |
| zeneventd | Event daemon (RabbitMQ consumer) |
| zenhub | Central hub (PB protocol gateway to ZODB) |
| zenhubworker | Hub worker pool (2 replicas) |
| zenjobs | Background job scheduler |
| zenactiond | Notification / alert action daemon |
| zope | Web UI (Zope application server, port 9080) |
| MetricConsumer | Metric ingestion WebSocket server |
| CentralQuery | Metric query proxy (serves graphs) |
| MetricShipper | Platform metric forwarder (Redis → MetricConsumer) |
| zproxy | Nginx reverse proxy, external entry point (NodePort 30980) |

### Collector Tier (one set per collector host)

| Service | Role |
|---|---|
| collectorredis | Per-collector metric buffer (Redis) |
| MetricShipper | Collector metric forwarder (collectorredis → MetricConsumer) |
| zenping | ICMP ping collector |

Additional collector daemons (zenperfsnmp, zenprocess, zenpython, etc.) follow the
same pattern as zenping. See `collector/README.md`.

---

## Quick Start

### 1. Prerequisites

```bash
# A running Kubernetes cluster (k3s, kind, or any distribution)
# kubectl configured to reach the cluster
# ~8 GB RAM minimum; see INSTALL.md for full prerequisites
```

### 2. Create namespace and apply secrets

```bash
kubectl apply -f namespace.yaml

# Copy the example secrets file and fill in credentials
cp secrets.yaml.example secrets.yaml
# Edit secrets.yaml — replace all <change-me> values
kubectl apply -f secrets.yaml
```

### 3. Apply ConfigMap

```bash
kubectl apply -f configmap.yaml
# See the IMPORTANT comment at the top of configmap.yaml about default credentials
```

### 4. Deploy infrastructure tier

```bash
kubectl apply -f infrastructure/
# Wait for all pods to reach 1/1 Running (~2 minutes)
kubectl get pods -n zenoss -l tier=infrastructure --watch
```

### 5. Deploy platform tier

```bash
kubectl apply -f platform/
# Wait for all pods — first boot takes ~4 minutes
# zope runs catalog-reindex automatically (~80 seconds)
kubectl get pods -n zenoss --watch
```

### 6. Deploy collector tier

```bash
# Apply the in-cluster collector ConfigMap
kubectl apply -f collector/configmap-collector.yaml
kubectl apply -f collector/
```

### 7. Access the UI

```bash
# zproxy exposes port 30980 via NodePort on the cluster node
# Replace <your-cluster-node-ip> with the IP address of your k3s node
# (run: kubectl get nodes -o wide  to find it)
curl http://<your-cluster-node-ip>:30980/zport/dmd
# Redirects to login. Default credentials: admin / zenoss
```

---

## Directory Structure

```
zenoss-k8s/
├── README.md
├── INSTALL.md                   # Step-by-step installation guide
├── KNOWN-GAPS.md                # Known functional gaps and workarounds
├── ARCHITECTURE-PRINCIPLES.md   # Design decisions, label strategy, service inventory
├── MIGRATION-JOURNEY.md         # Full migration narrative
├── CONTRIBUTING.md
├── LICENSE
├── namespace.yaml               # zenoss namespace
├── configmap.yaml               # All platform service configuration
├── configmap-collector-example.yaml  # Template for remote collector ConfigMap
├── secrets.yaml.example         # Credential template (do not commit secrets.yaml)
├── infrastructure/
│   ├── OPERATIONS.md        # Infrastructure ops reference
│   ├── mariadb.yaml
│   ├── redis.yaml
│   ├── rabbitmq.yaml
│   ├── memcached.yaml
│   ├── zookeeper.yaml
│   ├── solr.yaml
│   ├── victoriametrics.yaml
│   └── opentsdb-proxy.yaml
├── platform/
│   ├── OPERATIONS.md        # Platform ops reference, known workarounds
│   ├── zeneventserver.yaml
│   ├── zeneventd.yaml
│   ├── zenhub.yaml
│   ├── zenhubworker.yaml
│   ├── zenjobs.yaml
│   ├── zenactiond.yaml
│   ├── zope.yaml
│   ├── metricconsumer.yaml
│   ├── centralquery.yaml
│   ├── metricshipper.yaml
│   └── zproxy.yaml
└── collector/
    ├── README.md            # Collector design and customization guide
    ├── configmap-collector.yaml   # In-cluster (localhost) collector ConfigMap
    ├── collectorredis.yaml
    ├── metricshipper.yaml
    └── zenping.yaml
```

---

## Key Design Decisions

| ControlCenter Concept | Kubernetes Translation |
|---|---|
| Services hierarchy | Deployments/StatefulSets in `zenoss` namespace |
| Context variables (127.0.0.1 rewrites) | zenoss-config ConfigMap |
| Volumes (persistent) | StatefulSet `volumeClaimTemplates` |
| Volumes (tmp) | `emptyDir` |
| Prereqs | `initContainers` |
| HealthChecks | `readinessProbe` + `livenessProbe` |
| Endpoints (export) | ClusterIP `Service` |
| Endpoints (import) | ClusterDNS reference |
| Launch: manual | `replicas: 0` |
| controlplane_consumer :8444 | Omitted (CC-specific, no K8s equivalent) |

**VictoriaMetrics replaces HBase + OpenTSDB** — The original architecture used
ZooKeeper + HMaster + RegionServer + OpenTSDB. This 4-service stack exists solely
to store time-series metrics. VictoriaMetrics replaces all four with a single binary
that speaks the OpenTSDB protocol natively.

**Label strategy** — All resources use `app.kubernetes.io/name: <service>` and
`app.kubernetes.io/part-of: zenoss` (plus `tier: <infrastructure|platform|collector>`).

---

## Known Workarounds

**Single-node local-path storage** — All PVCs are provisioned by k3s
`local-path-provisioner`, which creates data directories on the local node
filesystem. Once a PVC is created, the pod that owns it can only schedule on
that node. Multi-node deployments require a distributed storage class (Longhorn
is recommended for k3s). Affected StatefulSets: `mariadb`, `redis`, `rabbitmq`,
`zookeeper`, `solr`, `victoriametrics`, `collectorredis`, `zenhub`,
`zeneventserver`, `zenjobs`, and the `zope-var` PVC.

**opentsdb-proxy shim** — serves two purposes. On the **write path**, MetricConsumer's
connection pool sends a raw OpenTSDB telnet `version\n` command to validate connections;
VictoriaMetrics does not implement this command, so the proxy intercepts it and returns a
stub response while passing all other traffic through. On the **read path**, CentralQuery
queries metrics using the OpenTSDB HTTP `/api/query` endpoint which VictoriaMetrics also
does not implement; the proxy translates these queries to VictoriaMetrics PromQL and
converts the responses back to OpenTSDB format. See `infrastructure/opentsdb-proxy.yaml`.

**Solr catalog auto-reindex** — When the Solr `zenoss_model` collection is recreated
(e.g., after a stale shard IP fix), the Zenoss model catalog is empty. The
`catalog-reindex` initContainer in `zope.yaml` detects this and rebuilds from ZODB
automatically on fresh installs, or blocks startup with a clear error on existing
deployments. See `ARCHITECTURE-PRINCIPLES.md` Known Gotchas.

---

## Documentation

| Document | Purpose |
|---|---|
| [INSTALL.md](INSTALL.md) | Step-by-step installation, first boot sequence, troubleshooting |
| [KNOWN-GAPS.md](KNOWN-GAPS.md) | Known functional gaps, workarounds, and long-term fix paths |
| [ARCHITECTURE-PRINCIPLES.md](ARCHITECTURE-PRINCIPLES.md) | Design principles, label strategy, service inventory, known gotchas |
| [MIGRATION-JOURNEY.md](MIGRATION-JOURNEY.md) | Full narrative of the migration — decisions, failures, lessons learned |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute, coding standards |
| [infrastructure/OPERATIONS.md](infrastructure/OPERATIONS.md) | Infrastructure tier ops reference |
| [platform/OPERATIONS.md](platform/OPERATIONS.md) | Platform tier ops reference, Solr recovery, boot sequence |
| [collector/README.md](collector/README.md) | Collector deployment and customization |
