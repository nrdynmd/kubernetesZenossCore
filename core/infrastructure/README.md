# Infrastructure Tier

Databases, message queues, search, and metrics storage. All other tiers
depend on services in this tier.

## Services

| Service | Manifest | Type | Image | Port(s) |
|---|---|---|---|---|
| MariaDB | mariadb.yaml | StatefulSet | mariadb:10.6 | 3306 |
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
kubectl apply -f core/infrastructure/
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

| Service | Memory Request | CPU Request | PVC Size |
|---|---|---|---|
| MariaDB | 1 Gi | 500m | 20 Gi |
| Redis | 256 Mi | 100m | 5 Gi |
| RabbitMQ | 512 Mi | 250m | 10 Gi |
| Memcached | 128 Mi | 100m | — |
| Memcached-Session | 128 Mi | 100m | — |
| ZooKeeper | 512 Mi | 250m | 5 Gi (data) + 5 Gi (datalog) |
| Solr | 512 Mi | 250m | 10 Gi |
| VictoriaMetrics | 512 Mi | 250m | 50 Gi |

## Notes

**MariaDB image change:** The original Zenoss ControlCenter deployment bundled
MariaDB 5.5 inside `zenoss/core_6.3:6.3.2_1`. This is replaced with the official
`mariadb:10.6` image which is actively maintained and supports the modern connection
pool configuration that Zenoss 6.x relies on. See `mariadb.yaml` for migration details.

**VictoriaMetrics replaces HBase + OpenTSDB:** The original Tier 02 plan used
ZooKeeper + HMaster + RegionServer + OpenTSDB (4 services, ~4 GB RAM). VictoriaMetrics
replaces all four with a single binary that speaks the OpenTSDB protocol natively.
See `MIGRATION-JOURNEY.md` for details.

**opentsdb-proxy:** MetricConsumer's connection pool validates connections by sending
a raw OpenTSDB telnet `version\n` command. VictoriaMetrics does not implement this
command. The proxy intercepts it and returns a stub response. See `opentsdb-proxy.yaml`.

**ZooKeeper scope:** This ZooKeeper is only for Solr coordination. It is not
related to the original HBase ZooKeeper (that stack was replaced by VictoriaMetrics).

For detailed operations notes see [OPERATIONS.md](OPERATIONS.md).
