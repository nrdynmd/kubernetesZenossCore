# Zenoss 6.9.0 Kubernetes Migration — Status

## Branch: zenoss-6.9.0
## Last Updated: May 2026

---

## Current State

Infrastructure tier is complete and validated. Platform tier manifests
were partially generated but the effort is paused pending a strategic
decision about whether 6.9.0 is the right target.

### What's Running
| Pod | Status |
|---|---|
| mariadb-model | ✓ Running |
| mariadb-events | ✓ Running |
| redis | ✓ Running |
| rabbitmq | ✓ Running |
| zodb | ✓ Running |

### What's Not Started
- Platform tier (zep, zenhub, zope, collector-local)
- Collector tier

---

## Why We Paused

### 1. 6.9.0 is a transitional release, not a complete one

Research into the prodbin source across versions revealed that Zenoss 6.9.0
represents an incomplete architectural transition, not a finished product:

**What was removed in 6.9.0:**
- Solr, ZooKeeper, HBase, OpenTSDB — entire infrastructure stack gone
- Memcached (x2) — session and object caching removed
- zproxy (nginx+Lua+pagespeed) — ingress layer removed
- CentralQuery, MetricConsumer, MetricShipper — metrics pipeline removed

**What was added/changed:**
- ZEO server replacing RelStorage/MySQL for ZODB
- Split MariaDB (model + events)
- Zing telemetry integration in ZEP (GCP Pub/Sub, cloud project IDs)

**The metrics pipeline was not replaced.** CentralQuery and MetricConsumer
are still referenced in the 6.9.0 prodbin source code — daemons still try
to post metrics, the UI still tries to query them — but no service definitions
exist for them in the 6.9.0 architecture. They were removed without replacement.

### 2. The architecture shift explains everything

After Virtana's acquisition of Zenoss, the product direction shifted from
a self-contained on-premise platform to a lightweight agent streaming data
to a cloud platform. The evidence:

- **Zing integration in ZEP**: `org.zenoss.zing.proto` — GCP Pub/Sub pipeline
  with hardcoded project IDs (`zing-dev-197522`, `zing-preview`, `zing-perf`).
  Events are designed to stream to Zenoss's cloud infrastructure.
- **Infrastructure removal**: All the heavyweight on-premise components
  (HBase, Solr, OpenTSDB) make no sense for a cloud-reporting agent.
- **Metrics gap**: Local metric query infrastructure (CentralQuery) was
  removed because metrics were intended to go to the cloud platform, not
  be queried locally.
- **prodbin frozen**: Last commit to the public repo is the 6.9.0 merge.
  No open source development after that.

### 3. 6.8.0 is the last complete on-premise release

| Version | ZODB | Memcached | Solr/HBase/OpenTSDB | Metrics Pipeline | Status |
|---|---|---|---|---|---|
| 6.3.2 | RelStorage/MySQL | Required | Required | Complete | ✓ Working in K8s |
| 6.8.0 | RelStorage/MySQL | Required | Required | Complete | Not yet built |
| 6.9.0 | ZEO | Gone | Gone | **Missing** | Incomplete |

6.8.0 has the complete on-premise feature set. 6.9.0 has a simplified
infrastructure but a broken metrics pipeline that was never completed
for open source use.

### 4. Learning value

The high-value learning in this project happens in two phases:
- **Architecture analysis** — understanding why things are built the way
  they are, debugging build problems, researching version history
- **Operational debugging** — once the platform is running, debugging
  real problems with real workloads

Writing boilerplate Kubernetes YAML following established patterns is
low-density learning. The next high-density phase is operational —
which requires a *complete* running platform, not a partially working one.

---

## Findings Worth Preserving

### Metrics fix mechanism (when revisiting)
If 6.9.0 is resumed, the metrics pipeline fix requires:

1. **UI graph queries** — add to `global.conf`:
   ```
   metric-url http://centralquery.zenoss.svc.cluster.local:8888
   ```

2. **Daemon metric posting** — add env var to all daemon pods:
   ```
   CONTROLPLANE_CONSUMER_URL=http://metricconsumer.zenoss.svc.cluster.local:8549/api/metrics/store
   ```
   Source: `Products/ZenUtils/controlplane/environment.py` reads
   `CONTROLPLANE_CONSUMER_URL` env var. No code changes needed.

3. **Services to build** (public repos exist):
   - CentralQuery: https://github.com/zenoss/query
   - MetricConsumer: https://github.com/zenoss/zenoss-metric-consumer
   - MetricShipper: https://github.com/zenoss/metricshipper

### Python symlink fix
`zenfunctions` hardcodes `/opt/zenoss/bin/python` which doesn't exist.
Fixed in xeenose `zenoss-core/Dockerfile`:
```
RUN ln -sf /usr/bin/python2 /opt/zenoss/bin/python
```
Without this, zenhub, zenhubworker, and all collectors fail immediately.

### Supervisord monolith architecture
The zenoss-core image was designed as a supervisord monolith, not
one-process-per-container. Three supervisor conf files:
- `/etc/supervisor/conf.d/zope.conf` — configure-zenoss.sh + zope
- `/etc/supervisor/conf.d/zenhub.conf` — zenhub + 2x zenhubworker
- `/etc/supervisor/conf.d/collectors.conf` — all collector daemons

Platform tier maps to three pods:
- `zope` — runs supervisord with zope.conf
- `zenhub` — runs supervisord with zenhub.conf
- `collector-local` — runs supervisord with collectors.conf
- `zep` — separate image, own entrypoint

### configure-zenoss.sh
Only called by zope's supervisor conf (priority 10, before zope starts).
Other pods (zenhub, collector) need global.conf rendered via an
initContainer that runs configure-zenoss.sh and writes to a shared emptyDir.

---

## Recommended Next Steps

### Option A — Finish 6.9.0 (learning exercise, known gaps)
Resume platform tier implementation. Accept metrics pipeline as a known
gap — daemons will log connection errors but function otherwise.
Good for learning Kubernetes operational debugging on a real workload.

### Option B — Build 6.8.0 (complete platform)
Build 6.8.0 images via xeenose using same approach as 6.9.0.
Architecture is identical to 6.3.2 which already runs in K8s —
manifests are mostly done. Full metrics pipeline, complete platform.
Better target for a fully functional Zenoss deployment.

### Option C — Both
Finish 6.9.0 K8s as a learning exercise, then build 6.8.0 as the
production-viable target. The 6.9.0 work teaches Kubernetes operational
skills; 6.8.0 gives a complete working platform.

---

## Related Documents

- `HANDOFF-K8S-69.md` — original K8s migration handoff
- `HANDOFF-PLATFORM.md` — platform tier handoff (ready to use if resuming)
- `INFRASTRUCTURE-COMPLETE.md` — infrastructure tier completion report
- `ARCHITECTURE-PRINCIPLES.md` — K8s design principles
- `../xeenose/KNOWN-GAPS.md` — xeenose build gaps and fix plans

