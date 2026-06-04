# Infrastructure Tier — Completion Report (infrastructure/)

## Pod Status

| Pod | Ready | Restarts | Image | Tier |
|---|---|---|---|---|
| mariadb-0 | 1/1 Running | 0 | zenoss/core_6.3:6.3.2_1 | infrastructure |
| redis-0 | 1/1 Running | 0 | zenoss/core_6.3:6.3.2_1 | infrastructure |
| rabbitmq-0 | 1/1 Running | 1 (expected) | rabbitmq:3-management | infrastructure |
| memcached-* | 1/1 Running | 0 | memcached:1.6-alpine | infrastructure |
| memcached-session-* | 1/1 Running | 0 | memcached:1.6-alpine | infrastructure |
| zookeeper-0 | 1/1 Running | 0 | zookeeper:3.8 | infrastructure |
| solr-0 | 1/1 Running | 0 | solr:6.6 | infrastructure |
| victoriametrics-0 | 1/1 Running | 0 | victoriametrics/victoria-metrics:v1.101.0 | data |

RabbitMQ restart=1 is from the postStart lifecycle hook (`rabbitmqctl`) racing with
the broker startup. The hook retries until it succeeds; Kubernetes counts the init
failure as a container restart. This is expected and documented in the old tier report.

---

## Validation Results

### MariaDB
```
kubectl exec -n zenoss mariadb-0 -- mysqladmin ping
mysqld is alive  ✓
```

### Redis
```
kubectl exec -n zenoss redis-0 -- redis-cli ping
PONG  ✓
```

### ZooKeeper
```
kubectl exec -n zenoss zookeeper-0 -- sh -c "echo ruok | nc localhost 2181"
imok  ✓
```

### RabbitMQ
`nc` is not present in `rabbitmq:3-management` — use the built-in diagnostics command:
```
kubectl exec -n zenoss rabbitmq-0 -- rabbitmq-diagnostics check_port_connectivity
Successfully connected to ports 5672, 15672, 15692, 44001 on node rabbit@rabbitmq-0  ✓
```

### Solr
```
kubectl exec -n zenoss solr-0 -- curl -sf \
  "http://localhost:8983/solr/admin/collections?action=LIST"
<arr name="collections"/>  — Solr healthy, collection empty (expected at this tier)
```

The `zenoss_model` collection is empty because it is created by the `ensure-solr-collection`
initContainer on the Zope pod. It will be populated when the platform tier is applied.
Solr itself is responding correctly (HTTP 200, status 0).

---

## Fixes Applied During Deployment

### RabbitMQ secret key mismatch
The `rabbitmq.yaml` manifest references secret key `amqppassword` (lowercase), but the
fresh namespace `zenoss-secrets` was created with key `AMQP_PASSWORD` (uppercase).

Fix: patch the secret to add the lowercase key:
```bash
kubectl patch secret zenoss-secrets -n zenoss --type='json' \
  -p='[{"op":"add","path":"/data/amqppassword","value":"<base64_of_zenoss>"}]'
```

**Fixed permanently in rabbitmq.yaml:** `secrets.yaml` is gitignored so it cannot carry a fix.
Instead, `rabbitmq.yaml` updated to reference `key: AMQP_PASSWORD` (uppercase), matching
the key defined in `secrets.yaml` and consistent with all other uppercase Secret keys.
No manual `kubectl patch` needed on future cluster rebuilds.

---

## Key Validation Notes

### RabbitMQ validation command
Never use `nc -z <remote> 5672` from inside the `rabbitmq:3-management` container —
the image has no `nc`. Always use `rabbitmq-diagnostics check_port_connectivity` from
inside the pod for self-validation. For external readiness checks (initContainers in
other pods) continue using `busybox:1.36` with `nc -z`.

### Solr collection is not created at infrastructure tier
The `zenoss_model` collection is created by Zope's `ensure-solr-collection` initContainer,
not by Solr itself. An empty collections list at this stage is correct. Do not treat it
as a Solr failure.

---

## opentsdb-proxy

### What It Does

A single Python asyncio TCP listener on port 4242. Protocol is detected from the first 8
bytes: HTTP methods (GET, POST) route to the HTTP handler; everything else routes to the
telnet handler. Both paths connect to VictoriaMetrics on different ports.

**Write path — telnet** (`MetricConsumer → opentsdb-proxy:4242 → victoriametrics-0:4242`)

MetricConsumer's `OpenTsdbClientPool` (Apache Commons Pool, `setTestOnBorrow=true`)
validates every connection by sending the OpenTSDB telnet `version\n` command. VictoriaMetrics
does not implement this command and returns an error, causing the pool to mark every connection
invalid and never write any metrics.

The proxy intercepts `version\n` on every occurrence (MetricConsumer sends it during both
`makeObject` and `validateObject`) and returns the well-formed stub:

```
net.opentsdb version 2.4.0 (revision: opentsdb-proxy, built_by: opentsdb-proxy)
```

All other telnet commands (`put`, etc.) are forwarded to VictoriaMetrics upstream.
Upstream connect is lazy — the proxy only opens a connection to VM:4242 on the first real
command, not on the `version` exchange. This avoids confusing VictoriaMetrics's
protocol-detect byte read.

The proxy connects to VictoriaMetrics via **pod DNS**
(`victoriametrics-0.victoriametrics.zenoss.svc.cluster.local:4242`), not the ClusterIP
Service. The `victoriametrics` ClusterIP Service only exposes port 8428; port 4242 is only
reachable via pod DNS.

**Read path — HTTP** (`CentralQuery → opentsdb-proxy:4242 → victoriametrics:8428`)

VictoriaMetrics implements neither the OpenTSDB HTTP read API (`GET /api/query`) on any
port. CentralQuery sends `GET /api/query` (with `m=aggregator:metric{tags}` params) or
`POST /api/query` (with JSON body) for every device performance graph.

The proxy translates these requests to VictoriaMetrics PromQL
(`GET /api/v1/query_range`) and converts the PromQL response back to OpenTSDB JSON format
(`[{metric, tags, aggregateTags, dps:{ts:val}}]`). Aggregator mapping: `sum`, `avg`/`mean`,
`max`, `min`, `count` map to the equivalent PromQL aggregation function applied with a
`by (__name__, <tag_keys>)` clause to preserve label context for CentralQuery's result
processor.

The read path connects to VictoriaMetrics via **Service DNS**
(`victoriametrics.zenoss.svc.cluster.local:8428`).

### Where the Code Lives

The proxy script is embedded in the `opentsdb-proxy-script` ConfigMap inside
`infrastructure/opentsdb-proxy.yaml`. It is mounted at `/app/proxy.py` inside the pod and
run with `python3 /app/proxy.py`. To update the proxy logic, edit the `proxy.py` key in
the ConfigMap and roll the Deployment:

```bash
kubectl apply -f infrastructure/opentsdb-proxy.yaml
kubectl rollout restart deployment/opentsdb-proxy -n zenoss
```

Environment variables (all have defaults):

| Var | Default | Purpose |
|---|---|---|
| `LISTEN_PORT` | `4242` | Proxy listen port |
| `VM_TSDB_HOST` | `victoriametrics-0.victoriametrics.zenoss.svc.cluster.local` | VM telnet upstream (pod DNS) |
| `VM_TSDB_PORT` | `4242` | VM telnet upstream port |
| `VM_HTTP_HOST` | `victoriametrics.zenoss.svc.cluster.local` | VM HTTP upstream (Service DNS) |
| `VM_HTTP_PORT` | `8428` | VM HTTP upstream port |
| `SLOW_QUERY_MS` | `500` | Slow query threshold (milliseconds) |

### Observability

**`/health` endpoint** — used by Kubernetes readiness and liveness probes:

```bash
kubectl exec -n zenoss deployment/opentsdb-proxy -- \
  wget -qO- http://localhost:4242/health
# → {"status":"ok"}
```

**`/stats` endpoint** — JSON counters snapshot:

```bash
kubectl exec -n zenoss deployment/opentsdb-proxy -- \
  wget -qO- http://localhost:4242/stats
```

```json
{
  "total_connections":  42,
  "telnet_connections": 10,
  "http_connections":   32,
  "active_connections": 3,
  "puts_received":      8471,
  "version_stubs":      25,
  "queries_received":   18,
  "errors":             0,
  "bytes_forwarded":    204800,
  "uptime_seconds":     3612
}
```

Counter meanings:

| Counter | What it tracks |
|---|---|
| `total_connections` | All connections accepted |
| `telnet_connections` | MetricConsumer write-path connections |
| `http_connections` | CentralQuery read-path connections |
| `active_connections` | Currently open connections |
| `puts_received` | OpenTSDB `put` commands forwarded to VM |
| `version_stubs` | `version\n` commands intercepted (stub returned) |
| `queries_received` | `/api/query` read-path requests handled |
| `errors` | Errors (VM connect failures, query parse failures, etc.) |
| `bytes_forwarded` | Bytes forwarded to VM on the telnet path |
| `uptime_seconds` | Seconds since proxy started |

**Structured logs** — every connection logged with type, source IP, and path:

```bash
kubectl logs -n zenoss deployment/opentsdb-proxy
# 2024-01-15 12:00:01 INFO telnet connection from ('10.42.0.8', 54321)
# 2024-01-15 12:00:01 INFO VM upstream connected for ('10.42.0.8', 54321)
# 2024-01-15 12:00:02 INFO HTTP GET /api/query from ('10.42.0.9', 43210)
# 2024-01-15 12:00:02 INFO query 'sum:pong_rtt_avg{...}' → PromQL '...' step=15s
# 2024-01-15 12:00:02 INFO query 45ms 1 series
```

**Slow query logging** — queries exceeding `SLOW_QUERY_MS` (default 500ms) are logged at
WARN level with timing and series count:

```
2024-01-15 12:05:10 WARNING SLOW QUERY 612ms 4 series: ['sum:sysUpTime{...}']
```

### Verifying the Proxy Is Working

```bash
# 1. Check pod is ready
kubectl get pod -n zenoss -l app.kubernetes.io/name=opentsdb-proxy

# 2. Check /stats — puts_received and version_stubs should be non-zero
#    if MetricConsumer has connected; queries_received non-zero if graphs are loading
kubectl exec -n zenoss deployment/opentsdb-proxy -- \
  wget -qO- http://localhost:4242/stats

# 3. Confirm VictoriaMetrics is receiving data on the write path
kubectl exec -n zenoss statefulset/victoriametrics -- \
  wget -qO- http://localhost:8428/metrics | grep vm_rows_inserted_total
# → vm_rows_inserted_total{type="opentsdb"} > 0 (after ~5 minutes of uptime)

# 4. Confirm read-path translation works end-to-end
#    Open a device performance graph in the Zenoss UI — if graphs render, the
#    read path is working. If graphs are blank, check queries_received in /stats.
```

### Diagnosing Failures

**Pod not ready / CrashLoopBackOff:**

```bash
kubectl describe pod -n zenoss -l app.kubernetes.io/name=opentsdb-proxy
kubectl logs -n zenoss deployment/opentsdb-proxy --previous
```

Most startup failures are Python import errors or port binding conflicts. The proxy
requires only the Python standard library and has no dependencies to install.

**MetricConsumer not writing (puts_received stays at 0):**

1. Check `version_stubs` — if zero, MetricConsumer has not connected at all (check
   MetricConsumer logs: `kubectl logs -n zenoss deployment/metricconsumer`)
2. Check `errors` counter — if non-zero, check logs for VM connect failures
3. Check that `victoriametrics-0.victoriametrics.zenoss.svc.cluster.local:4242` is
   reachable from the proxy pod:
   ```bash
   kubectl exec -n zenoss deployment/opentsdb-proxy -- \
     python3 -c "import socket; s=socket.create_connection(('victoriametrics-0.victoriametrics.zenoss.svc.cluster.local',4242),5); print('ok')"
   ```

**Device graphs blank (queries_received stays at 0):**

1. Check CentralQuery is running: `kubectl get pod -n zenoss -l app.kubernetes.io/name=centralquery`
2. Check CentralQuery logs for connection errors to the proxy:
   ```bash
   kubectl exec -n zenoss deployment/centralquery -- \
     tail -50 /opt/zenoss/log/centralquery.log
   ```
3. Manually exercise the read path:
   ```bash
   kubectl exec -n zenoss deployment/opentsdb-proxy -- \
     wget -qO- 'http://localhost:4242/api/query?start=1h-ago&m=sum:sysUpTime'
   # → JSON array (may be empty if no matching metrics, but must not error)
   ```

**errors counter incrementing:**

Check the logs for the specific error:

```bash
kubectl logs -n zenoss deployment/opentsdb-proxy | grep ERROR
```

Common causes: VM upstream unreachable, malformed query from CentralQuery, PromQL
parse failure. The logs include full Python tracebacks for query errors (`exc_info=True`).

### Long-Term Fix

The proxy exists because two Zenoss components speak OpenTSDB protocols that VictoriaMetrics
does not implement. Removing it requires addressing each path independently:

**Write path** — switch the metric pipeline from OpenTSDB telnet to VictoriaMetrics native
Prometheus remote-write (`POST /api/v1/write` on port 8428). This requires changes to
MetricConsumer (`metric-consumer-app`) to use a Prometheus remote-write client instead of
the OpenTSDB client pool. Once MetricConsumer writes to VM:8428 directly, the opentsdb-proxy
is no longer in the write path.

**Read path** — patch CentralQuery (`centralquery` project) to query VictoriaMetrics via
PromQL (GET `/api/v1/query_range` on port 8428) instead of the OpenTSDB HTTP `/api/query`
endpoint. Once CentralQuery reads from VM:8428 directly, the opentsdb-proxy is no longer
in the read path.

Both changes require Java source modifications to Zenoss components. Until then, the proxy
is required for both metric ingestion and device performance graphs.

---

## Directory Structure Applied

```
infrastructure/
  mariadb.yaml          StatefulSet + PDB + Service (ClusterIP + headless)
  redis.yaml            StatefulSet + PDB + Service (ClusterIP + headless)
  rabbitmq.yaml         StatefulSet + PDB + Service (ClusterIP + headless)
  memcached.yaml        Deployment×2 + PDB×2 + Service×2 (memcached + memcached-session)
  zookeeper.yaml        StatefulSet + PDB + Service (ClusterIP + headless)
  solr.yaml             StatefulSet + PDB + Service (ClusterIP + headless)

The repo root also includes:
  (no platform/ applied yet — see next tier)
```

VictoriaMetrics (`victoriametrics.yaml`) was placed in `infrastructure/` rather
than a separate `data/` directory. It is applied alongside infrastructure.

---

## Apply Sequence (fresh namespace)

```bash
kubectl apply -f configmap.yaml
kubectl apply -f secrets.yaml       # apply manually — gitignored
kubectl apply -f infrastructure/
```

Wait for all pods to reach 1/1 Running (~2-3 minutes). Then validate.
