# Platform Tier

Zenoss application services: the event pipeline, model hub, UI, and metrics pipeline.
Depends entirely on the infrastructure tier being Running.

## Services

| Service | Manifest | Type | Port(s) | Role |
|---|---|---|---|---|
| zeneventserver (ZEP) | zeneventserver.yaml | StatefulSet | 8084 | Event processing engine, Lucene index |
| zeneventd | zeneventd.yaml | Deployment | — | Event daemon, RabbitMQ consumer |
| zenhub | zenhub.yaml | StatefulSet | 8789 (PB), 8081 (XML-RPC) | Central hub, ZODB gateway |
| zenhubworker | zenhubworker.yaml | StatefulSet | — | Hub worker pool (2 replicas) |
| zenjobs | zenjobs.yaml | Deployment | — | Background job scheduler |
| zenactiond | zenactiond.yaml | Deployment | — | Notification/alert daemon |
| zope | zope.yaml | Deployment | 9080 | Web UI (Zope application server) |
| MetricConsumer | metricconsumer.yaml | Deployment | 8443 | Metric ingestion WebSocket server |
| CentralQuery | centralquery.yaml | Deployment | 8888 | Metric query proxy, serves graphs |
| MetricShipper | metricshipper.yaml | Deployment | — | Platform metric forwarder |
| zproxy | zproxy.yaml | Deployment | 8080 → NodePort 30980 | Nginx reverse proxy, external access |

## Apply

```bash
kubectl apply -f core/platform/
```

First boot takes ~5 minutes. The `zope` pod runs `catalog-reindex` automatically
on first boot (adds ~80 seconds). Watch progress:

```bash
kubectl get pods -n zenoss --watch
```

## The Three Pipelines

### Event Pipeline
```
Event source → RabbitMQ → zeneventd → zeneventserver (ZEP, Lucene index)
                                           ↓
                                        zenactiond (notifications)
```

### Metric Pipeline
```
collector daemon → collectorredis → MetricShipper(collector) ──┐
                                                                 ↓
platform daemon health → central redis → MetricShipper(platform) → MetricConsumer → opentsdb-proxy → VictoriaMetrics
                                                                                            ↓
                                                                                       CentralQuery
```

### Model Pipeline (ZODB)
```
Zope UI → zenhub (port 8789) → zenhubworker → MariaDB (zodb database)
                     ↑
               zenping, zenmodeler, etc. (collectors)
```

## Validation

```bash
# ZEP heartbeats (confirms zenhub + zeneventd + zenactiond are registered)
kubectl exec -n zenoss statefulset/zeneventserver -- \
  curl -sf http://localhost:8084/zeneventserver/api/1.0/heartbeats

# ZenHub workers
kubectl exec -n zenoss statefulset/zenhub -- \
  tail -5 /opt/zenoss/log/zenhub.log
# → Worker 0 reporting for work
# → Worker 1 reporting for work

# Zope UI
curl -sv -o /dev/null http://<node-ip>:30980/zport/dmd
# → 302 redirect to login (expected)

# CentralQuery (serves performance graphs)
curl -sf http://<node-ip>:30980/static/performance/query/visualization.js | head -3
# → JavaScript content
```

## Solr Catalog (model catalog)

The `zope` pod runs three initContainers before starting:
1. `fix-permissions` — sets PVC ownership for the zenoss user
2. `wait-for-mariadb` — waits for MariaDB to accept connections
3. `ensure-solr-collection` — creates `zenoss_model` collection if it doesn't exist
4. `catalog-reindex` — rebuilds the Solr catalog from ZODB if empty (fresh install)

On existing deployments, if the catalog is found empty (indicating data loss),
`catalog-reindex` exits 1 and blocks zope startup. See `OPERATIONS.md` for recovery.

## Known Workarounds

**opentsdb-proxy** — MetricConsumer cannot connect directly to VictoriaMetrics
due to an `OpenTsdbClientPool` `setTestOnBorrow` behavior. See
`core/infrastructure/OPERATIONS.md` and `MIGRATION-JOURNEY.md`.

For detailed operations see [OPERATIONS.md](OPERATIONS.md).
