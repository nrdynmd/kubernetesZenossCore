# Platform Tier — Operations Reference (platform/)

---

## Fresh Install Boot Sequence

A technical reference for what happens during first boot. For timing and high-level steps,
see [INSTALL.md](../INSTALL.md). This section covers the internals of each initContainer,
the mariadb readiness gating mechanism, expected log output, and how to diagnose stalls.

### Full Dependency Chain

```
kubectl apply -f infrastructure/
  mariadb-0 starts
    └─ docker-entrypoint.sh: creates zodb, zodb_session, zenoss_zep databases
    └─ mounts init-zenoss-dbs.sql from ConfigMap: alters charsets, grants zenoss user
    └─ readiness probe: FAILS until object_state table has rows
       (probe: mysqladmin ping AND SELECT 1 FROM object_state LIMIT 1)

  redis-0, rabbitmq-0, memcached, zookeeper-0, solr-0, victoriametrics-0 start in parallel
    └─ solr-0: creates zenoss_model collection only after zope's ensure-solr-collection runs

kubectl apply -f platform/
  All platform pods start simultaneously
  │
  Each non-zope pod (zeneventserver, zeneventd, zenhub, zenhubworker, etc.):
    └─ wait-for-mariadb initContainer: nc -z mariadb.zenoss.svc.cluster.local 3306
       → ClusterIP has NO ENDPOINTS (mariadb NotReady) → blocks here for 5-10 min
  │
  zope runs its initContainers in sequence:
    ├─ fix-permissions     runs busybox:1.36, chowns /opt/zenoss/var to uid 1337:1337
    │   (runs as root — only initContainer that requires root)
    │
    ├─ wait-for-mariadb    polls headless DNS (mariadb-0.mariadb-headless.zenoss)
    │   NOT the ClusterIP — intentionally bypasses the readiness gate to avoid deadlock
    │   polls mysqladmin ping every 5s until MariaDB accepts connections
    │   → exits when MariaDB is up (databases created, but object_state not yet populated)
    │
    ├─ ensure-solr-collection
    │   MUST run BEFORE zodb-init: zenbuild --xml calls XmlDataLoader.loadDatabase()
    │   which indexes device classes into the Solr catalog during initialization.
    │   If zenoss_model does not exist when zenbuild runs, XmlDataLoader fails before
    │   transaction.commit() — leaving ZODB with only the DmdBuilder skeleton (~2,336
    │   objects) and no device class hierarchy. zodb-init then restarts, finds 2,336
    │   objects, skips zenbuild, and the device classes are never loaded. Result:
    │   AttributeError: devtypes, missing dmd.Devices.Discovered, and wizard errors.
    │   Phase 1: polls Solr Collections API until HTTP 200
    │   Phase 2: polls zenoss_model ping until "status":"OK" (SolrCloud shard leader elected)
    │   Creates zenoss_model collection if absent (idempotent)
    │   Duration: 30–60 sec (mostly SolrCloud election wait on restart)
    │
    ├─ zodb-init           checks object_state row count via headless DNS
    │   SELECT COUNT(*) FROM object_state → returns 0 on fresh install
    │   → runs zenbuild --xml:
    │       sed rewrites global.conf to use headless hostname (avoids ClusterIP deadlock)
    │       zenbuild connects to MariaDB via headless DNS
    │       DmdBuilder.build(): creates Application root, ZentinelPortal, zport hierarchy
    │       XmlDataLoader.loadDatabase(): loads device classes, event classes, manufacturers
    │           from XML files; indexes into Solr zenoss_model (collection now exists)
    │       Creates ~45,700 ZODB objects in MariaDB (zodb database)
    │       Duration: 5–10 minutes
    │   → on zenbuild exit 0: mariadb readiness probe now passes
    │       object_state has rows → mariadb Ready → ClusterIP has endpoints
    │       ALL platform pods blocked on wait-for-mariadb unblock simultaneously
    │
    ├─ create-admin-user  opens ZODB via Zope2.configure()/Zope2.app()
    │   checks app.acl_users.userManager.listUserIds() for 'admin'
    │   → fresh install: calls doAddUser('admin', $ZENOSS_ADMIN_PASSWORD) on root PAS
    │       assigns Manager + ZenManager roles via root roleManager
    │       commits and exits (~30 sec)
    │   → restart: admin already present, transaction.abort(), exits immediately
    │   WHY root acl_users: pasmonkey.py routes admin auth to getPhysicalRoot().acl_users,
    │   not zport.acl_users — admin must exist at the root PAS level for login to work
    │
    └─ catalog-reindex
        Queries Solr for numFound
        numFound > 0:         skip, exit 0 (normal restart path)
        numFound == 0, .configured absent: fresh install path
            runs: zencatalog run --createcatalog --forceindex --workers 2
            Duration: ~80 sec, indexes ~6,860 objects
            writes /opt/zenoss/var/.configured marker (done implicitly by zope on first start)
        numFound == 0, .configured present: data loss → exit 1, Zope blocked
            operator must run zencatalog manually, then restart zope

  zope main container starts (runzope)
    └─ ZenHub workers connect (zenhubworker-0, zenhubworker-1 report for work)
    └─ All dependent daemons finish their wait-for-mariadb and start in parallel
```

### Expected Log Patterns

**mariadb — readiness probe failing (expected during zenbuild):**
```
# kubectl describe pod -n zenoss mariadb-0
Readiness probe failed: ... Table 'zodb.object_state' doesn't exist
# or after table exists but empty:
Readiness probe failed: exit code 1
```
This is expected and will self-resolve when zenbuild finishes.

**zope — zodb-init running zenbuild:**
```
# kubectl logs -n zenoss -l app.kubernetes.io/name=zope -c zodb-init
Checking ZODB initialization state...
ZODB uninitialized — running zenbuild --xml...
# ... zenbuild output (several minutes) ...
zenbuild complete — ZODB initialized.
```

**zope — create-admin-user on fresh install:**
```
# kubectl logs -n zenoss -l app.kubernetes.io/name=zope -c create-admin-user
Admin user created successfully in root acl_users.
```

**zope — create-admin-user on restart (admin already exists):**
```
# kubectl logs -n zenoss -l app.kubernetes.io/name=zope -c create-admin-user
Admin user already exists in root acl_users, skipping.
```

**zope — catalog-reindex on fresh install:**
```
# kubectl logs -n zenoss -l app.kubernetes.io/name=zope -c catalog-reindex
Solr catalog numFound: 0
Fresh install (.configured not found) — empty catalog expected, running reindex.
# ... zencatalog output (~80 sec) ...
Reindex complete. 6860 documents indexed.
```

**Other platform pods — unblocking after mariadb Ready:**
```
# kubectl logs -n zenoss zenhub-0 -c wait-for-mariadb
Waiting for MariaDB to be ready...
# ... repeating every 5 sec for 5-10 min ...
MariaDB is ready.
```

### How mariadb Readiness Gating Works

The MariaDB readiness probe runs two checks:

```bash
# Check 1: MariaDB accepts connections
mysql --protocol TCP -u root -h 127.0.0.1 -P 3306 -e 'select 1'

# Check 2: ZODB has been initialized
mysql --protocol TCP -u zenoss -pzenoss -h 127.0.0.1 -P 3306 zodb \
  -e "SELECT 1 FROM object_state LIMIT 1;"
```

Both must succeed for the pod to be Ready. Until Check 2 passes, the `mariadb` ClusterIP
Service has no endpoints — any pod that does `nc -z mariadb.zenoss... 3306` via the ClusterIP
gets connection refused and retries.

This gate means **all platform services automatically wait for ZODB initialization** without
needing explicit `wait-for-zope` initContainers. The dependency is enforced by the storage
layer, not by application-level coordination.

Zope's `wait-for-mariadb` initContainer bypasses this gate intentionally by using the
**headless** DNS name (`mariadb-0.mariadb-headless.zenoss.svc.cluster.local`), which
resolves to the pod IP directly regardless of readiness. This breaks the potential deadlock:
if zope also waited on the ClusterIP, it would block on mariadb's readiness gate, but mariadb
can't become Ready until zope's zodb-init runs zenbuild.

### Diagnosing a Stall

**Step 1: Identify which phase is stuck**

```bash
kubectl get pod -n zenoss -l app.kubernetes.io/name=zope
# STATUS column shows: Init:0/6, Init:1/6, Init:2/6, etc.
# Numbers map to: fix-permissions, wait-for-mariadb, ensure-solr-collection, zodb-init, create-admin-user, catalog-reindex
```

**Step 2: Check the specific initContainer**

```bash
# Replace <name> with the stuck initContainer name
kubectl logs -n zenoss -l app.kubernetes.io/name=zope -c <name> --follow
```

**Step 3: Common stalls and their causes**

| Stuck At | Likely Cause | Diagnosis |
|---|---|---|
| `wait-for-mariadb` (zope) | MariaDB pod not started or CrashLoop | `kubectl get pods -n zenoss -l app.kubernetes.io/name=mariadb` |
| `zodb-init` hanging | MariaDB up but zenbuild crash | Stream zodb-init logs; check for Python errors after zenbuild output |
| `ensure-solr-collection` Phase 2 | Solr SolrCloud shard election stuck | `kubectl exec -n zenoss statefulset/solr -- curl -sf 'http://localhost:8983/solr/zenoss_model/admin/ping'` |
| `catalog-reindex` exit 1 | Existing deployment, empty catalog | See Solr Catalog Recovery section below |
| Other pods stuck on `wait-for-mariadb` | zenbuild not finished yet | Normal — wait for zodb-init to complete |

**Step 4: Check events for resource pressure**

```bash
kubectl get events -n zenoss --sort-by='.lastTimestamp' | tail -20
# Look for: OOMKilled, Evicted, FailedScheduling
```

---

# Platform Tier — Completion Report (platform/)

## Pod Status

| Pod | Ready | Restarts | Image | Tier |
|---|---|---|---|---|
| zeneventserver-0 | 1/1 Running | 0 | zenoss/core_6.3:6.3.2_1 | resmgr |
| zeneventd-* | 1/1 Running | 0 | zenoss/core_6.3:6.3.2_1 | resmgr |
| zenhub-0 | 1/1 Running | 0 | zenoss/core_6.3:6.3.2_1 | resmgr |
| zenhubworker-0 | 1/1 Running | 0 | zenoss/core_6.3:6.3.2_1 | resmgr |
| zenhubworker-1 | 1/1 Running | 0 | zenoss/core_6.3:6.3.2_1 | resmgr |
| zenjobs-* | 1/1 Running | 0 | zenoss/core_6.3:6.3.2_1 | resmgr |
| zenactiond-* | 1/1 Running | 0 | zenoss/core_6.3:6.3.2_1 | resmgr |
| zope-* | 1/1 Running | 0 | zenoss/core_6.3:6.3.2_1 | frontend |
| metricconsumer-* | 1/1 Running | 0 | zenoss/core_6.3:6.3.2_1 | resmgr |
| centralquery-* | 1/1 Running | 0 | zenoss/core_6.3:6.3.2_1 | resmgr |
| metricshipper-* | 1/1 Running | 0 | zenoss/core_6.3:6.3.2_1 | resmgr |
| zproxy-* | 1/1 Running | 0 | zenoss/core_6.3:6.3.2_1 | frontend |

All 12 platform pods (8 resmgr/frontend + 3 metrics pipeline + 1 zproxy) are 1/1 Running.
Total cluster pod count: 21 (9 infrastructure/data + 12 platform). Includes opentsdb-proxy
(data tier shim — see Resolved Issues below).

---

## Validation Results

### zeneventserver heartbeats API
```
kubectl exec -n zenoss zeneventserver-0 -- \
  curl -sf http://localhost:8084/zeneventserver/api/1.0/heartbeats
```
Result: three daemons registered — zenactiond, zeneventd, zenhub ✓

### zenhub workers
`kubectl logs` shows nothing (logs go to `/opt/zenoss/log/zenhub.log`, not stdout).
Read from inside the pod:
```
kubectl exec -n zenoss zenhub-0 -- tail -5 /opt/zenoss/log/zenhub.log
```
Result:
```
Worker 0 reporting for work
Worker 1 reporting for work
```
✓

### Zope UI (via zproxy)
```
curl -sv -o /dev/null http://195.201.43.82:30980/zport/dmd
```
Result: `302 → /zport/acl_users/cookieAuthHelper/login_form?came_from=...` ✓

Served through zproxy (nginx). NodePort 30980 is now on the zproxy Service;
zope's Service is ClusterIP (internal only).

### visualization.js (via zproxy → CentralQuery)
```
curl -sf http://195.201.43.82:30980/static/performance/query/visualization.js | head -3
```
Result: JavaScript content ✓

zproxy routes `/static/performance/*` to `centralquery:8888`.
Performance graphs will load in the UI.

---

## Post-Deployment Toolbox Checks

Toolbox binaries are not on the default `$PATH` inside the Zope pod.
Always prefix with `export PATH=$PATH:/opt/zenoss/bin`.

`zencatalogscan -f` prompts for y/n confirmation when run non-interactively.
Pipe with `echo y | zencatalogscan -f`.

```
export PATH=$PATH:/opt/zenoss/bin ZENHOME=/opt/zenoss
findposkeyerror -f        → 0 errors, 57,889 objects scanned  ✓
zenrelationscan -f        → 0 errors, 10,084 items scanned    ✓
echo y | zencatalogscan -f → 0 errors, all 5 catalogs clean   ✓
```

### Solr catalog reindex — automated on fresh installs

The `catalog-reindex` initContainer in `zope.yaml` (runs after
`ensure-solr-collection`) handles the reindex automatically on fresh
deployments. It detects an empty Solr catalog and runs:

```
zencatalog run --createcatalog --forceindex --workers 2
```

This takes ~80 seconds and indexes ~6,860 objects. Zope starts normally after
it completes. No manual intervention required on first boot.

**Use `--workers 2`, not the default 8.** 8 workers OOMKills the Zope pod
(1Gi memory limit). 2 workers completes safely in ~80 seconds.

**If you need to run the reindex manually** (e.g., after catalog data loss on
an existing deployment), see the Solr Catalog Recovery section below.

---

## Solr Catalog Recovery

The `catalog-reindex` initContainer in `zope.yaml` blocks Zope startup when it
detects an empty Solr catalog on an existing deployment (`.configured` flag
present on the `zope-var` PVC). This is a deliberate fail-fast: an empty catalog
on an existing deployment indicates data loss, not a normal state.

**Triggers:**
- Solr `zenoss_model` collection was deleted and recreated (e.g., stale shard IP fix)
- Solr PVC was lost or recreated
- Solr data directory corruption

**Symptom:** The `catalog-reindex` initContainer exits 1; `kubectl logs -n zenoss
-l app=zope -c catalog-reindex` shows the ERROR banner.

**Recovery:**

```bash
# Step 1: Run the reindex from any running pod that has Zenoss tooling.
# If zope itself is blocked, use zenhub-0 which shares the ZODB config:
kubectl exec -n zenoss zenhub-0 -- /bin/bash -c \
  "export PATH=\$PATH:/opt/zenoss/bin && \
   zencatalog run --createcatalog --forceindex --workers 2"

# Alternatively, if a zope pod is running (previous replicaset still up):
kubectl exec -n zenoss deployment/zope -- /bin/bash -c \
  "export PATH=\$PATH:/opt/zenoss/bin && \
   zencatalog run --createcatalog --forceindex --workers 2"

# Step 2: Restart zope — the initContainer re-runs, finds numFound > 0, exits 0:
kubectl rollout restart deployment/zope -n zenoss
```

Expect ~80 seconds for the reindex (~6,860 objects on a standard deployment).
After restart, verify with:

```bash
kubectl logs -n zenoss -l app=zope -c catalog-reindex
# Expected: "Catalog has N documents, skipping reindex."
```

---

## Solr Race Condition Fix (applied in this session)

**Problem:** `ensure-solr-collection` used to check only the Collections LIST
API, then exit immediately if `zenoss_model` already existed. On reboot, the
collection exists so the check passed in milliseconds — before SolrCloud
finished shard leader election. Zope started and the first `zencatalog` reindex
committed data that wasn't yet visible to queries, requiring a manual second run.

**Fix:** Added a Phase 2 query-readiness check to `ensure-solr-collection`:

```bash
# After collection exists check:
until curl -sf "http://solr.../solr/zenoss_model/select?q=*:*&rows=0" \
  | grep -q '"status":0'; do
  echo "zenoss_model not query-ready, retrying in 5s..."
  sleep 5
done
```

This polls the actual query endpoint until SolrCloud accepts queries, not just
until the Collections API responds. Zope cannot start until Solr is
query-ready, eliminating the race condition.

---

## Key Discoveries

### 1. Toolbox binaries not on default PATH
`/opt/zenoss/bin` is not in `$PATH` inside the Zope pod. All toolbox commands
(`findposkeyerror`, `zenrelationscan`, `zencatalogscan`, `zencatalog`) require
`export PATH=$PATH:/opt/zenoss/bin` first.

### 2. zenhub worker logs go to file, not stdout
`kubectl logs zenhub-0` returns empty. Worker registration appears in
`/opt/zenoss/log/zenhub.log`. This applies to all ZENOSS_DAEMON=1 processes.
Use `kubectl exec -- tail -f /opt/zenoss/log/<daemon>.log` to read them.

### 3. Solr schema has only two Zenoss fields
The `zenoss_model` schema stores only `uid` and `modelindex_uid`. There is no
`meta_type` field. The model catalog is uid-path based — `meta_type:X` queries
against Solr will always return 0. Use uid path traversal or ZODB catalog
queries instead.

### 4. zencatalog reindex needs --workers 2
Default worker count OOMKills the Zope pod. 2 workers is the safe maximum
with a 1Gi memory limit.

### 5. zencatalogscan requires interactive y/n confirmation
When run non-interactively (kubectl exec without -t), pipe `echo y |` before
the command or the tool exits with `EOFError: EOF when reading a line`.

---

## Workload Type Decisions

| Service | Type | Reason |
|---|---|---|
| zeneventserver | StatefulSet | PVC for Lucene index |
| zeneventd | Deployment | Stateless consumer |
| zenhub | StatefulSet | Stable identity, CC locks to 1 instance |
| zenhubworker | StatefulSet | Stable pod names for integer workerid extraction |
| zenjobs | Deployment | Stateless worker |
| zenactiond | Deployment | Stateless, single instance |
| zope | Deployment | Stateless (ZODB in MariaDB, var on PVC) |
| metricconsumer | Deployment | Stateless JVM service |
| centralquery | Deployment | Stateless JVM service |
| metricshipper | Deployment | Stateless Go/supervisord process |
| zproxy | Deployment | Stateless nginx reverse proxy |

---

## Persistent Storage

| PVC | Size | Mount | Service |
|---|---|---|---|
| zeneventserver-data-zeneventserver-0 | 10Gi | /opt/zenoss/var/zeneventserver | Lucene index |
| zope-var | 5Gi | /opt/zenoss/var | Zope var directory |

---

## Apply Sequence

```bash
# After infrastructure tier is fully Running:
kubectl apply -f platform/

# Wait for all pods to reach 1/1 Running (~5 minutes on first boot).
# The zope pod runs catalog-reindex automatically (~80 seconds).

# Optional post-deployment integrity checks (from inside Zope pod):
kubectl exec -n zenoss deployment/zope -- bash -c "
  export PATH=\$PATH:/opt/zenoss/bin ZENHOME=/opt/zenoss
  findposkeyerror -f
  zenrelationscan -f
  echo y | zencatalogscan -f
"
```

---

## Metrics Pipeline and CONTROLPLANE_CONSUMER_URL

Three metrics pipeline services deployed in `platform/`:

| Service | Port | Role |
|---|---|---|
| metricconsumer | 8443 | Ingestion endpoint (WebSocket + REST); writes to VictoriaMetrics |
| centralquery | 8888 | Query proxy; serves visualization.js and query API |
| metricshipper | — | Reads metrics from central Redis; posts to MetricConsumer |

`CONTROLPLANE_CONSUMER_URL` is set on all 7 platform daemon pods (`zope`, `zeneventserver`, `zeneventd`, `zenhub`, `zenhubworker`, `zenjobs`, `zenactiond`) via `configMapKeyRef` referencing the `zenoss-config` ConfigMap:

```
CONTROLPLANE_CONSUMER_URL=http://metricconsumer.zenoss.svc.cluster.local:8443/api/metrics/store
```

MetricReporter.py reads this env var to know where to POST daemon metrics. Without it, daemons default to `http://localhost:22350` which is unreachable and generates connection errors in the log.

**Collector daemons** (zenping) have `CONTROLPLANE_CONSUMER_URL` set in `zenoss-collector-config`. Collector metrics flow through `collectorredis` → `MetricShipper(collector)` → MetricConsumer → VictoriaMetrics. See Resolved Issues — Collector metric pipeline.

### Metrics ingestion confirmed

```
vm_rows_inserted_total{type="opentsdb"} = 4,269,839
```

Validated 2026-06-02. All 5 pong metrics (`pong_rtt_avg`, `pong_rtt_min`, `pong_rtt_max`,
`pong_rtt_stddev`, `pong_rtt_losspct`) confirmed flowing through the collector pipeline:
`collectorredis → MetricShipper(collector) → MetricConsumer → opentsdb-proxy → VictoriaMetrics`.
CentralQuery returns data for device graphs with HTTP 200 (no NPE).

**Note:** MetricConsumer routes through `opentsdb-proxy` (see Resolved Issues —
MetricConsumer zero ingestion). The proxy is a temporary shim; see Known Gaps for the
long-term replacement path.

---

## Known Gaps (Future Work)

### 1. ~~Collector metric pipeline not yet deployed~~ RESOLVED — see Resolved Issues

### 2. opentsdb-proxy shim needs long-term replacement
`infrastructure/opentsdb-proxy.yaml` is a temporary TCP proxy that intercepts the
OpenTSDB telnet `version\n` command before it reaches VictoriaMetrics. It exists because
MetricConsumer's connection pool (`OpenTsdbClientPool`) hardcodes `setTestOnBorrow=true`
and VictoriaMetrics does not implement the `version` command on its OpenTSDB port.

**Long-term fix options (pick one):**
- **Option A (preferred):** Switch the metric pipeline to VictoriaMetrics native Prometheus
  remote-write API (`POST /api/v1/write` on port 8428). Removes the OpenTSDB protocol
  dependency entirely and eliminates the proxy.
- **Option B:** Replace the Apache Commons Pool OpenTSDB client in
  `metric-consumer-app-0.1.7.jar` with a client that does not require `version` validation.
  Requires a Java source change to the Zenoss metric-consumer-app project.

Until one of these is done, `opentsdb-proxy` must remain deployed and the
`opentsdb-writer`/`opentsdb-reader` Service selectors must point to it, not to
VictoriaMetrics directly.

---

## Resolved Issues

### visualization.js (RESOLVED — zproxy deployed)
NodePort 30980 previously pointed directly at Zope; `/static/performance/query/*` was not
proxied. Fixed by deploying zproxy as the external entry point (NodePort 30980 moved from
zope Service to zproxy Service). zproxy routes `/static/performance/*` → `centralquery:8888`.

### MetricConsumer zero ingestion (RESOLVED — opentsdb-proxy deployed)

`vm_rows_inserted_total{type="opentsdb"}` was stuck at 0 for 42+ hours despite MetricShipper
reporting successful forwarding to MetricConsumer.

**Root cause:** MetricConsumer's `OpenTsdbClientPool` hardcodes `setTestOnBorrow(true)` in
Java source — no YAML config key exists to disable it. The pool validates connections by
sending the raw TCP OpenTSDB telnet `version\n` command. VictoriaMetrics returns
`HTTP/1.1 400 Bad Request` for `version\n` (only `put` is supported on port 4242). The pool
marks every connection invalid and never delivers one, so no metrics are ever written.
Config-based fixes were investigated and confirmed impossible.

**Fix:** Deployed `opentsdb-proxy` (Python TCP proxy, `infrastructure/opentsdb-proxy.yaml`)
that intercepts `version\n` anywhere in the client→upstream TCP stream and returns a stub
plaintext response. All other data (`put` commands) is forwarded to VictoriaMetrics port 4242.
The `opentsdb-writer` and `opentsdb-reader` Service selectors were updated to point to the proxy.

**Validation:** `vm_rows_inserted_total{type="opentsdb"} = 758,883` confirmed 2026-06-01.

**Note:** This is a temporary fix. See Known Gaps → opentsdb-proxy shim for the long-term path.

### Collector metric pipeline (RESOLVED — 2026-06-02)

Collector daemons (zenping) were writing metrics to central redis instead of
`collectorredis`, bypassing the per-collector buffer and leaving the collector
MetricShipper reading an empty queue.

**Root cause:** `zenping.yaml` mounted `global.conf` from the platform
`zenoss-config` ConfigMap, which has `redis-url` pointing to central redis.

**Fix:**
- Added `global.conf` key to `zenoss-collector-config` with `redis-host`/`redis-url`
  pointing to `collectorredis.zenoss:6379/0/metrics`.
- Updated `zenping.yaml` to mount `global.conf` from `zenoss-collector-config`
  instead of `zenoss-config`.
- Fixed `metricshipper.yaml` in `zenoss-collector-config` from `redisurl .../metrics2`
  to `redisurl .../metrics` (write/read key mismatch that would have prevented draining).

**Validation (2026-06-02):**
- `zenping global.conf`: `redis-host collectorredis.zenoss.svc.cluster.local` ✓
- `central redis LLEN metrics`: stays 0 (zenping no longer writes there) ✓
- `collectorredis LLEN metrics`: drains to 0 (MetricShipper consuming) ✓
- Collector MetricShipper: `totalIncoming=595, totalOutgoing=595, errors=0` ✓
- All 5 pong metrics confirmed in VictoriaMetrics with fresh timestamps ✓
- CentralQuery: 40 datapoints returned for 10-min pong_rtt_avg window, HTTP 200 ✓

### Solr Phase 2 check wt=json (RESOLVED — fixed in zope.yaml)
`ensure-solr-collection` Phase 2 query now includes `&wt=json` to force JSON output.
Solr's default XML response caused `grep -q '"status":0'` to never match, leaving
the init container polling indefinitely on rolling restarts.

---

## Cluster State After Platform Tier

**Total: 21 pods (9 infrastructure/data + 12 platform)**

| Pod | Status | Tier |
|---|---|---|
| mariadb-0 | 1/1 Running | infrastructure |
| redis-0 | 1/1 Running | infrastructure |
| rabbitmq-0 | 1/1 Running | infrastructure |
| memcached-* | 1/1 Running | infrastructure |
| memcached-session-* | 1/1 Running | infrastructure |
| zookeeper-0 | 1/1 Running | infrastructure |
| solr-0 | 1/1 Running | infrastructure |
| victoriametrics-0 | 1/1 Running | data |
| opentsdb-proxy-* | 1/1 Running | data (shim) |
| zeneventserver-0 | 1/1 Running | resmgr |
| zeneventd-* | 1/1 Running | resmgr |
| zenhub-0 | 1/1 Running | resmgr |
| zenhubworker-0 | 1/1 Running | resmgr |
| zenhubworker-1 | 1/1 Running | resmgr |
| zenjobs-* | 1/1 Running | resmgr |
| zenactiond-* | 1/1 Running | resmgr |
| metricconsumer-* | 1/1 Running | resmgr |
| centralquery-* | 1/1 Running | resmgr |
| metricshipper-* | 1/1 Running | resmgr |
| zope-* | 1/1 Running | frontend |
| zproxy-* | 1/1 Running | frontend |
