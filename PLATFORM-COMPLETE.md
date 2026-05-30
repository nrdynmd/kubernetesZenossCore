# Platform Tier — Completion Report (core/platform/)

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

All 8 platform pods reached 1/1 Running within ~3 minutes of apply.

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

### Zope UI
```
curl -sv -o /dev/null http://195.201.43.82:30980/zport/dmd
```
Result: `302 → /zport/acl_users/cookieAuthHelper/login_form?came_from=...` ✓

This is correct unauthenticated behavior. Zope is up and serving requests.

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

### Solr reindex — must be run twice on fresh deployments

```
zencatalog run --createcatalog --forceindex --workers 2
```

**IMPORTANT:** On fresh deployments, run this command **twice**. The first run
indexes 6,840 objects and completes in ~83 seconds, but templates may not yet
appear in the UI. The second run makes them visible.

Root cause: The first run commits data to Solr while Solr's SolrCloud shard
leader election may not be fully complete. The data lands in Solr (document
count is identical both runs) but is not yet visible to queries. The second
run re-commits after Solr is fully settled.

**Use `--workers 2`, not the default 8.** 8 workers OOMKills the Zope pod
(1Gi memory limit). 2 workers completes safely in ~83 seconds.

**Alternative:** The `ensure-solr-collection` initContainer in `zope.yaml`
could be extended to trigger the reindex automatically after collection
creation (first boot only). This would require a zenoss/core_6.3 initContainer
after `ensure-solr-collection` that checks if the collection was just created
and, if so, runs `zencatalog`. Not yet implemented — left as a future
improvement.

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
kubectl apply -f core/platform/

# Wait for all pods to reach 1/1 Running (~3 minutes).

# Post-deployment (from inside Zope pod):
kubectl exec -n zenoss deployment/zope -- bash -c "
  export PATH=\$PATH:/opt/zenoss/bin ZENHOME=/opt/zenoss
  findposkeyerror -f
  zenrelationscan -f
  echo y | zencatalogscan -f
  zencatalog run --createcatalog --forceindex --workers 2
  zencatalog run --createcatalog --forceindex --workers 2
"
```

Run `zencatalog` twice — the second run is required for templates to appear
in the UI on fresh deployments.

---

## Cluster State After Platform Tier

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
| zeneventserver-0 | 1/1 Running | resmgr |
| zeneventd-* | 1/1 Running | resmgr |
| zenhub-0 | 1/1 Running | resmgr |
| zenhubworker-0 | 1/1 Running | resmgr |
| zenhubworker-1 | 1/1 Running | resmgr |
| zenjobs-* | 1/1 Running | resmgr |
| zenactiond-* | 1/1 Running | resmgr |
| zope-* | 1/1 Running | frontend |
