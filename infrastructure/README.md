# Infrastructure Tier

Databases, message queues, search, and metrics storage. All other tiers
depend on services in this tier.

## Services

| Service | Manifest | Type | Image | Port(s) |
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

## Apply

```bash
kubectl apply -f infrastructure/
```

Wait for all pods to reach `1/1 Running` (~2 minutes):

```bash
kubectl get pods -n zenoss -l app.kubernetes.io/part-of=zenoss --watch
```

## Validation

```bash
# MariaDB
kubectl exec -n zenoss statefulset/mariadb -- mysqladmin ping
# → mysqld is alive

# Redis
kubectl exec -n zenoss statefulset/redis -- redis-cli ping
# → PONG

# RabbitMQ
kubectl exec -n zenoss statefulset/rabbitmq -- rabbitmq-diagnostics check_port_connectivity
# → Successfully connected to ports 5672, 15672...

# ZooKeeper
kubectl exec -n zenoss statefulset/zookeeper -- sh -c "echo ruok | nc localhost 2181"
# → imok

# Solr
kubectl exec -n zenoss statefulset/solr -- curl -sf \
  "http://localhost:8983/solr/admin/collections?action=LIST"
# → Solr responds (collection list may be empty at this tier — expected)

# VictoriaMetrics
kubectl exec -n zenoss statefulset/victoriametrics -- \
  wget -qO- http://localhost:8428/metrics | grep vm_rows_inserted_total
```

## Resource Requirements

Observed steady-state requests (sized from actual usage on a single-device test deployment):

| Service | Memory Request | CPU Request | PVC Size |
|---|---|---|---|
| MariaDB | 1Gi | 500m | 20 Gi |
| Redis | 32 Mi | 50m | 5 Gi |
| RabbitMQ | 512 Mi | 100m | 10 Gi |
| Memcached | 64 Mi | 25m | — |
| Memcached-Session | 16 Mi | 25m | — |
| ZooKeeper | 256 Mi | 25m | 5 Gi (data) + 5 Gi (datalog) |
| Solr | 1 Gi | 25m | 10 Gi |
| VictoriaMetrics | 64 Mi | 25m | 50 Gi |

Limits are set generously above requests to absorb burst. Requests will need to increase
for production deployments monitoring many devices — MariaDB, Redis, and Solr in particular
scale with model size.

## VictoriaMetrics and External Dashboarding

VictoriaMetrics was chosen to replace the original HBase + OpenTSDB 4-service stack. Beyond
the resource savings, it exposes a **Prometheus-compatible API on port 8428**, enabling two
parallel access patterns:

| Path | Who Uses It | Protocol |
|---|---|---|
| Legacy (write): MetricConsumer → opentsdb-proxy → VictoriaMetrics:4242 | Zenoss metric ingestion | OpenTSDB telnet |
| Legacy (read): CentralQuery → opentsdb-proxy → VictoriaMetrics:8428 | Zenoss UI performance graphs | OpenTSDB HTTP → PromQL |
| Prometheus-native: external tool → VictoriaMetrics:8428 | Grafana, Perses, any PromQL client | PromQL / MetricsQL |

The `opentsdb-proxy` serves two roles. On the **write path**, it intercepts MetricConsumer's
`version\n` connection-pool validation command that VictoriaMetrics does not implement. On
the **read path**, it translates CentralQuery's OpenTSDB HTTP `/api/query` requests to
VictoriaMetrics PromQL and converts responses back to OpenTSDB format. External dashboarding
tools connect **directly** to VictoriaMetrics port 8428 — no proxy needed.

To connect Grafana or another tool, add a NodePort or Ingress on port 8428 and configure
a Prometheus datasource. All device metrics are immediately queryable. The built-in
VictoriaMetrics UI is also available at `http://victoriametrics:8428/vmui` from within
the cluster.

See [MIGRATION-JOURNEY.md](../MIGRATION-JOURNEY.md) for full context on the VictoriaMetrics
decision and the long-term plan to remove the opentsdb-proxy.

## Notes

**MariaDB:** The deployment uses the MariaDB bundled inside `zenoss/core_6.3:6.3.2_1` via
a `db-bootstrap` initContainer that copies the pre-built data directory from the image to
the PVC on first start. This preserves the pre-initialized ZODB schema, ZenPack
registrations, and device class hierarchy that Zenoss expects — eliminating the need for
a first-run `zenbuild` initialization step.

**VictoriaMetrics replaces HBase + OpenTSDB:** The original Tier 02 plan used
ZooKeeper + HMaster + RegionServer + OpenTSDB (4 services, ~4 GB RAM). VictoriaMetrics
replaces all four with a single binary that speaks the OpenTSDB protocol natively.
See `MIGRATION-JOURNEY.md` for details.

**opentsdb-proxy:** Serves two purposes. On the write path, MetricConsumer's connection
pool validates connections by sending an OpenTSDB telnet `version\n` command that
VictoriaMetrics does not implement — the proxy intercepts and returns a stub response. On
the read path, CentralQuery queries metrics via the OpenTSDB HTTP `/api/query` endpoint
which VictoriaMetrics also does not implement — the proxy translates to VictoriaMetrics
PromQL and converts responses back to OpenTSDB format. See `opentsdb-proxy.yaml`.

**ZooKeeper scope:** This ZooKeeper is only for Solr coordination. It is not
related to the original HBase ZooKeeper (that stack was replaced by VictoriaMetrics).

For detailed operations notes see [OPERATIONS.md](OPERATIONS.md).
