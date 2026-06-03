# Migration Journey: Zenoss Core 6.3.2 from ControlCenter to Kubernetes

A narrative account of porting Zenoss Core 6.3.2 from Zenoss ControlCenter (Docker Swarm)
to a production-grade Kubernetes deployment. Written for the community — if you're doing
the same migration, this is what we learned.

---

## Executive Summary

Zenoss ControlCenter (CC) is end-of-life. It uses a bespoke Docker Swarm orchestration layer
that predates Kubernetes adoption and can't run on modern infrastructure without painful version
locks. This project replaces CC with plain Kubernetes manifests: no CC, no Control Center agent,
no serviced binary — just `kubectl apply`.

The result is a 3-tier architecture (infrastructure → platform → collector) that deploys to any
Kubernetes cluster with ~12 GB RAM. Every design choice is documented here so future maintainers
can understand what's running and why.

---

## Why This Migration

### ControlCenter End-of-Life

ControlCenter was Zenoss's internal orchestration platform built on Docker Swarm before Kubernetes
became the de facto standard. By the time this project started, CC was no longer maintained and
required a specific (old) version of Docker to run. New kernel versions broke it. Modern cloud
instances couldn't run it. The choice was: pin to a legacy OS or migrate.

### Kubernetes Portability

A Kubernetes deployment runs anywhere: bare metal, k3s on a dev laptop, EKS, GKE, or AKS.
The manifests in this repo have been tested on k3s (single-node) and are written to be portable
to multi-node clusters without modification — `podAntiAffinity` rules are `preferred`, not
`required`, so a single-node cluster doesn't deadlock.

### Community Benefit

Zenoss has a large installed base of Core users running on CC. There is no official migration
path. This repository is intended to fill that gap — a fully working, documented, open-source
deployment that the community can use, fork, and extend.

---

## Architecture Decisions

### VictoriaMetrics Instead of HBase + OpenTSDB

The original Zenoss CC deployment used a 4-service metrics stack: ZooKeeper (HBase
coordination), HMaster, RegionServer (HBase), and OpenTSDB on top. This consumed ~4 GB RAM
for a stack that stored one type of data: time-series device metrics.

VictoriaMetrics replaces all four with a single binary. It natively speaks the OpenTSDB
telnet and HTTP ingest protocols, which is exactly what Zenoss's MetricConsumer sends. It
also has a query API, a built-in UI at `/vmui`, and uses ~512 MB RAM at idle.

The tradeoff: VictoriaMetrics's HTTP query API is InfluxDB-compatible, not OpenTSDB-compatible.
Zenoss's CentralQuery service makes OpenTSDB-format queries for performance graphs. This is
handled by `opentsdb-proxy` — see the Known Workarounds section.

One ZooKeeper remains: it's used by Solr for collection coordination, not by the metrics stack.

### Collector Isolation

Each collector host (a host running Zenoss daemons like zenping, zenperfsnmp, etc.) has its
own Redis buffer (`collectorredis`) and its own `MetricShipper` instance. This mirrors the
CC architecture where each collector had isolated metric queuing.

The critical detail: collector daemons read `global.conf` to find their Redis host. By default,
`global.conf` points to central Redis (the platform instance). Collectors must mount an
overriding `global.conf` from `zenoss-collector-config` that redirects to `collectorredis`.
Without this, collector metrics go to central Redis, bypass the collector MetricShipper pipeline,
and are never forwarded to MetricConsumer.

### StatefulSet vs Deployment

StatefulSets are used for services that need stable pod identity or persistent storage:
MariaDB, Redis, RabbitMQ, ZooKeeper, Solr, VictoriaMetrics, ZEP (zeneventserver), ZenHub,
ZenHubWorker, and collectorredis.

Deployments are used for stateless services that can be replaced without identity concerns:
Memcached, zeneventd, zenjobs, zenactiond, zope, MetricConsumer, CentralQuery, MetricShipper,
zproxy, opentsdb-proxy, and collector daemons.

Zope is a Deployment even though it uses a PVC (`zope-var`). Zope doesn't need stable
network identity (it's accessed via zproxy) and only runs one replica. The PVC is bound by
claim name, not by StatefulSet ordinal, which is correct here.

### MariaDB 10.6 Instead of Bundled 5.5

The `zenoss/core_6.3:6.3.2_1` image contains an embedded MariaDB 5.5. CC ran this embedded
instance. MariaDB 5.5 is from 2013, has no active security maintenance, and uses a connection
model that conflicts with modern connection pool behavior.

Zenoss 6.x itself supports MariaDB 10.x — the application code is not tied to 5.5. Using
the official `mariadb:10.6` image gives an actively maintained database, better performance,
and a clear upgrade path. The database initialization (`zenoss-init`) runs correctly against 10.6.

---

## The Three Pipelines

### Event Pipeline

```
Event source → RabbitMQ → zeneventd → zeneventserver (ZEP, Lucene index)
                                           ↓
                                        zenactiond (notifications)
```

This pipeline is the closest to a direct port. RabbitMQ, ZEP, zeneventd, and zenactiond
all existed in CC and are deployed here as equivalent Kubernetes services. The main change
is explicit service discovery: in CC, services found each other via the CC internal DNS.
Here, each service uses the Kubernetes DNS name `<service>.zenoss.svc.cluster.local`.

### Metric Pipeline

```
collector daemon → collectorredis → MetricShipper(collector) ──┐
                                                                 ↓
platform daemon health → central redis → MetricShipper(platform) → MetricConsumer → opentsdb-proxy → VictoriaMetrics
                                                                                            ↓
                                                                                       CentralQuery (performance graphs)
```

Two separate MetricShipper instances: one reads from `collectorredis` (collector device metrics),
one reads from central `redis` (platform daemon health metrics). They both write to the same
MetricConsumer endpoint. MetricConsumer forwards to opentsdb-proxy, which forwards to
VictoriaMetrics.

CentralQuery sits in front of VictoriaMetrics for the UI's performance graph queries.

### Model Pipeline (ZODB)

```
Zope UI → zenhub (port 8789) → zenhubworker → MariaDB (zodb database)
                     ↑
               zenping, zenmodeler, etc. (collectors)
```

ZODB is the Zenoss object database. All model data (devices, device classes, monitoring
templates) lives here. ZenHub is the gateway: both Zope (UI) and collector daemons connect
to ZenHub on port 8789 (PB protocol) for all model reads and writes. ZenHubWorker does the
actual work; ZenHub coordinates.

Solr is the model search catalog. It mirrors ZODB object UIDs and attributes for fast
search queries. The Zope UI's device list queries Solr, not ZODB directly. An empty Solr
catalog means zero visible devices even when ZODB has data — see Known Gotchas.

---

## Service-by-Service Challenges

### MariaDB: Version Incompatibility with Connection Pools

**Problem:** The original plan used the embedded MariaDB 5.5 from `zenoss/core_6.3:6.3.2_1`.
When extracted and run as a standalone container, the JDBC connection pool configuration
Zenoss uses (`testOnBorrow`, `validationQuery`) behaved differently against 5.5 than against
10.x. Under load, connections would stall.

**Resolution:** Switched to the official `mariadb:10.6` image. The Zenoss schema initializer
(`zenoss-init`) runs cleanly against 10.6. Connection pool behavior is stable.

**Long-term:** `mariadb:10.6` is in LTS but will eventually EOL. The natural next step is
`mariadb:10.11` (current LTS as of 2025). The schema is portable.

### Solr: Stale Shard IP Race Condition

**Problem:** When Solr restarts, ZooKeeper retains the old shard registration from the previous
pod IP. If ZenHubWorker starts before Solr has re-registered the `zenoss_model` shard under
its new IP, ZenHub attempts to index objects to the stale IP and fails with connection errors.
This produced mysterious "no live SolrServers available" errors that were pod-start-order
dependent.

**Resolution:** The `wait-for-solr-ready` initContainer in `zenhubworker.yaml` uses a two-phase
check: first waits for the Solr Collections API to respond, then waits for the `zenoss_model`
shard to report `"status":"OK"` on the ping endpoint. This ensures the shard is live and
reachable before ZenHubWorker starts, regardless of restart timing.

**Why two phases?** The Collections API (`admin/collections?action=LIST`) returns successfully
as soon as Solr starts, before shards are ready. Checking only that phase still produced
occasional race conditions on fast restarts. The shard ping (`zenoss_model/admin/ping`) only
returns OK after the shard leader is elected and the index is available.

### MetricConsumer: OpenTSDB `version` Command Incompatibility

**Problem:** MetricConsumer uses an `OpenTsdbClientPool` to manage connections to the OpenTSDB
telnet endpoint. The pool validates connections before use by sending `version\n` and expecting
a version string back. VictoriaMetrics implements the OpenTSDB `put` command but not `version`.
When the pool sent `version\n`, VictoriaMetrics returned nothing (or an error), the pool marked
the connection invalid, and metrics were never written.

**Diagnosis:** Running `nc -v victoriametrics 4242` and typing `version` showed no response.
The MetricConsumer log showed `setTestOnBorrow` validation failures.

**Resolution:** `opentsdb-proxy` — a small Python `asyncio` TCP proxy that sits between
MetricConsumer (port 4242 of the proxy) and VictoriaMetrics (port 4242 of the real service).
The proxy intercepts lines starting with `version`, returns a stub response
(`version 2.4.0 [...]\n`), and passes everything else through unchanged.

**Long-term fix path:** File an upstream issue with VictoriaMetrics to implement the `version`
telnet command. The response content doesn't matter — MetricConsumer only checks that a
response arrives. Alternatively, if MetricConsumer becomes configurable to disable
`setTestOnBorrow`, the proxy can be removed.

### Collector Redis Routing

**Problem:** Collector daemons (zenping, zenperfsnmp, etc.) read `global.conf` to find their
Redis host. The platform `global.conf` (in `zenoss-config`) points to `redis.zenoss.svc.cluster.local`
(central Redis). If collector pods mount the platform `global.conf`, their metrics go to central
Redis and are never picked up by the collector MetricShipper. They appear in the wrong queue
and eventually expire.

**Diagnosis:** The symptom was MetricShipper(collector) reporting zero messages consumed while
`redis-cli llen metrics` on central Redis showed growing queues.

**Resolution:** Collector pods mount `global.conf` from `zenoss-collector-config` (not
`zenoss-config`). The collector ConfigMap's `global.conf` sets `redis-host` and `redis-url`
to `collectorredis.zenoss.svc.cluster.local`. This is a required convention documented in
`CONTRIBUTING.md`. Omitting it is a silent failure — the daemon runs fine but metrics go to
the wrong place.

### opentsdb-proxy: Read API Gap

**Problem:** CentralQuery uses VictoriaMetrics for performance graph data. It makes HTTP
queries in OpenTSDB format (`/api/query`). VictoriaMetrics has an HTTP query API but it's
InfluxDB-compatible, not OpenTSDB-compatible. The `/api/query` path exists but returns
data in a different format than OpenTSDB.

**Current status:** The opentsdb-proxy handles the write-path mismatch (`version` command).
The read-path mismatch (CentralQuery → VictoriaMetrics query format) is an outstanding gap.
Performance graphs in the Zope UI may return empty or error for some metric types.

**Long-term fix path:** Options in order of preference:
1. Configure CentralQuery to use VictoriaMetrics's native PromQL/MetricsQL HTTP API directly
   (requires CentralQuery config changes or a fork)
2. Extend opentsdb-proxy to also translate OpenTSDB read queries to VictoriaMetrics MetricsQL
3. Add a proper OpenTSDB-compatible API adapter (e.g., `otsdb-to-vm-proxy` if one exists)

---

## Known Workarounds Still in Place

| Workaround | Why It Exists | Long-term Fix |
|---|---|---|
| `opentsdb-proxy` (write path) | MetricConsumer `setTestOnBorrow` sends `version\n`; VictoriaMetrics doesn't implement it | VictoriaMetrics upstream: implement `version` telnet command |
| `opentsdb-proxy` (read path gap) | CentralQuery uses OpenTSDB HTTP query format; VictoriaMetrics uses MetricsQL | Configure or extend CentralQuery to use MetricsQL; or extend proxy |
| `wait-for-solr-ready` two-phase check | ZooKeeper retains stale shard IPs after Solr restart | Solr ephemeral node TTL tuning or ZK client reconnect logic in ZenHubWorker |
| `catalog-reindex` fail-fast | Zope would start with empty catalog and serve no devices | Automatic detection is now in place; operator must run `zencatalog` manually on catalog loss |
| `--workers 2` on `zencatalog` | Default 8 workers OOMKills the 1Gi zope pod during reindex | Increase zope memory limit, or tune `zencatalog` worker count configuration |

---

## Known Gaps and Pending Work

### Collector Daemons

Only `zenping` is deployed as an example collector. A production deployment will also need:
- `zenperfsnmp` — SNMP performance collection
- `zenmodeler` — device model discovery
- `zensyslog` — syslog receiver
- `zentrap` — SNMP trap receiver
- `zenpython` — Python-based collection framework (used by many ZenPacks)
- `zenprocess` — process monitoring

Each follows the pattern in `collector/zenping.yaml` and `CONTRIBUTING.md`.

### Grafana

The `02-data/grafana.yaml` manifest from the original plan was removed as superseded. A
proper Grafana integration should:
1. Deploy Grafana with a VictoriaMetrics datasource
2. Pre-load Zenoss dashboards (device metrics, event rates, ZenHub worker health)
3. Expose via zproxy or a separate NodePort

### Ingress

The current external access is via `zproxy` NodePort 30980. A production deployment should
use a proper Kubernetes Ingress with TLS termination. The `zproxy` Deployment can sit behind
an Ingress controller without modification — it already handles the reverse proxy logic
internally.

### TLS Between Services

Inter-service communication is plaintext. In a production environment, mTLS via a service
mesh (Istio, Linkerd) or at minimum TLS on the MariaDB and RabbitMQ connections is recommended.

### ZenHub High Availability

ZenHub runs as a single-replica StatefulSet. In CC, ZenHub supported a worker pool but not
active-active HA for the coordinator itself. The current deployment mirrors that. Adding
ZenHub HA requires upstream Zenoss changes.

---

## Lessons Learned

**Start with the data tier.** Every platform service depends on MariaDB, Redis, RabbitMQ, and
Solr. Getting these four right — correct images, correct init, correct PVC sizing — determines
whether everything else works. Don't attempt platform services until you've verified each
infrastructure service with its validation command.

**Startup ordering is a first-class problem.** Kubernetes doesn't have native service
dependencies. Every service that depends on another needs an initContainer that checks actual
service health (not just DNS resolution). DNS is available before the service is ready.
`nc -z host port` checks TCP connectivity but not application readiness. Always check the
service's health endpoint if one exists.

**Silent failures are the hardest bugs.** The collector Redis routing bug and the MetricConsumer
`version` command bug both produced zero errors in the collector or consumer logs. Everything
appeared to start successfully. The failure only appeared when you noticed metrics weren't
being stored hours later. When wiring new data pipelines, add end-to-end verification early.

**Label selectors are immutable.** If you need to change `app: name` to `app.kubernetes.io/name: name`
on a Deployment or StatefulSet, you must `kubectl delete` the resource first. `kubectl apply`
will fail with an immutable field error. This is not a warning — it will block your rollout.
Plan label strategy before first deploy; changing it later requires deletion.

**`kubectl delete -f` deletes PVCs.** If a manifest file defines both a workload and a PVC,
`kubectl delete -f <manifest>` will delete both. The local-path-provisioner uses `Delete`
reclaim policy, so the PV data is gone immediately. Always delete workloads separately from
storage, or use `kubectl delete deployment/name` instead of `kubectl delete -f`.

**The `.configured` flag is the deployment oracle.** Zope writes `/opt/zenoss/var/.configured`
after its first successful initialization. This flag distinguishes a fresh install (where
an empty Solr catalog is expected) from an existing deployment (where an empty catalog means
data loss). Any automated behavior that should differ between fresh install and restart should
consult this flag.

**VictoriaMetrics is the right call.** Four services (ZooKeeper+HBase+OpenTSDB) replaced by
one, with better performance and half the RAM. The only cost was the `opentsdb-proxy` shim
for the `version` command. That shim is ~60 lines of Python and will outlive HBase by years.

---

## VictoriaMetrics and External Dashboarding

### Why VictoriaMetrics Was Chosen

VictoriaMetrics was chosen for three reasons beyond simply replacing HBase + OpenTSDB:

1. **Native OpenTSDB ingest protocol.** MetricConsumer, MetricShipper, and CentralQuery all
   speak OpenTSDB. VictoriaMetrics accepts OpenTSDB telnet `put` commands on port 4242 and
   the OpenTSDB HTTP API on port 8428. Zero changes required to the Zenoss metric pipeline.

2. **Single binary, minimal footprint.** Replaces four services (ZooKeeper coordination,
   HBase HMaster, HBase RegionServer, OpenTSDB) with one pod using ~64–256 MiB RAM at
   steady state. This was the single biggest resource win in the migration.

3. **Prometheus-compatible API.** VictoriaMetrics exposes a full Prometheus-compatible
   HTTP API on port 8428 — the same port as its built-in UI (`/vmui`). This was a deliberate
   choice to make external dashboarding tools a zero-infrastructure addition.

### Two Access Patterns for Metric Data

The deployment supports two parallel access patterns for time-series data:

```
                         ┌─────────────────────────────────┐
                         │       VictoriaMetrics            │
                         │    victoriametrics:4242 (ingest)  │
                         │    victoriametrics:8428 (query)   │
                         └──────────┬──────────────┬─────────┘
                                    │              │
                    ┌───────────────┘              └──────────────────┐
                    ▼                                                  ▼
         Legacy OpenTSDB path                         Prometheus-native path
         (Zenoss UI graphs)                           (external tools)
                    │                                                  │
         CentralQuery :8888                            Grafana, Perses, Netdata,
              │                                        or any PromQL client
         opentsdb-proxy :4242                          connects directly to
              │                                        victoriametrics:8428
         VictoriaMetrics :4242
```

**Legacy path (Zenoss UI):** CentralQuery makes OpenTSDB-format HTTP queries. These are
routed through `opentsdb-proxy` for the telnet write path. The query path goes directly to
VictoriaMetrics's OpenTSDB query endpoint.

**Prometheus-native path (external tools):** Any Prometheus-compatible tool can connect
directly to `victoriametrics.zenoss.svc.cluster.local:8428` without any proxy or adapter.
VictoriaMetrics's MetricsQL is a superset of PromQL — standard PromQL queries work as-is.

### Connecting an External Dashboarding Tool

To expose VictoriaMetrics to a dashboarding tool running outside the cluster, add a
NodePort to the `victoriametrics` Service:

```bash
kubectl patch service victoriametrics -n zenoss \
  --type='json' \
  -p='[{"op":"add","path":"/spec/ports/-","value":{"name":"http-external","port":8428,"nodePort":30842,"protocol":"TCP"}}]'
# Then change type to NodePort if needed
```

Or add an Ingress that routes `/victoriametrics` to `victoriametrics:8428`.

In Grafana, add a Prometheus datasource with URL `http://<node-ip>:30842`. All device
metrics (pong RTT, SNMP counters, etc.) are queryable immediately.

### The opentsdb-proxy Is Temporary

The `opentsdb-proxy` shim exists because MetricConsumer's Java connection pool hardcodes
`setTestOnBorrow=true` and validates connections by sending the raw OpenTSDB telnet
`version\n` command, which VictoriaMetrics does not implement.

The proxy is a temporary bridge on the **write path only** (MetricConsumer → VictoriaMetrics).
The long-term vision is to remove the OpenTSDB protocol dependency entirely by switching
MetricConsumer to VictoriaMetrics's native Prometheus remote-write API (`POST /api/v1/write`
on port 8428). That change removes the proxy, removes the protocol mismatch, and makes the
write path and query path symmetric: both use the Prometheus/MetricsQL API.

Until that change is made, `opentsdb-proxy` must remain deployed.
