# Infrastructure Tier — Complete

**Date:** 2026-05-09
**Branch:** zenoss-6.8.0
**Tier:** core/infrastructure

## Status

All 8 infrastructure pods Running and validated.

```
NAME                                 READY   STATUS    RESTARTS
mariadb-0                            1/1     Running   0
memcached-7d9c855d78-xxg2t           1/1     Running   0
memcached-session-7b6664fcb7-w5c8q   1/1     Running   0
rabbitmq-0                           1/1     Running   2
redis-0                              1/1     Running   1
solr-0                               1/1     Running   0
victoriametrics-0                    1/1     Running   0
zookeeper-0                          1/1     Running   0
```

## Services Written

| File | Workload | Image | Notes |
|------|----------|-------|-------|
| mariadb.yaml | StatefulSet | mariadb:10.6 | Single instance, 3 databases |
| redis.yaml | StatefulSet | redis:7.0-alpine | Cache-only, no PVC |
| rabbitmq.yaml | StatefulSet | rabbitmq:3.11-management | /zenoss vhost, zenoss user |
| memcached.yaml | Deployment x2 | memcached:1.6-alpine | zodb cache + session cache |
| solr.yaml | StatefulSet | solr:6.6 | SolrCloud mode, ZK-backed |
| zookeeper.yaml | StatefulSet | zookeeper:3.8 | Solr coordination only |
| victoriametrics.yaml | StatefulSet | victoria-metrics:v1.101.0 | Replaces HBase+OpenTSDB |

## Validation

```
MariaDB:     mysqladmin ping → alive
Redis:       redis-cli ping → PONG
ZooKeeper:   echo ruok → imok
RabbitMQ:    rabbitmqctl status → Uptime: 24436s
Solr:        curl /solr/admin/info/system → HTTP 200
VictoriaMetrics: curl /api/v1/query → status:success
Memcached:   echo stats | nc 11211 → STAT uptime
Memcached-session: echo stats | nc 11211 → STAT uptime
```

MariaDB database verification:
```
mysql -u root -e "SHOW DATABASES" → zodb, zodb_session, zenoss_zep ✓
SHOW GRANTS FOR 'zenoss'@'%' → ALL on zodb.*, zodb_session.*, zenoss_zep.* ✓
```

## Key Differences from 6.3.2 Reference

- **MariaDB**: Official `mariadb:10.6` replaces zenoss image running mysqld.
  Databases created via `MARIADB_DATABASE` env var + init SQL ConfigMap.
  3 databases in single instance (matches original CC deployment).
  Uses `ZEP_DB_PASSWORD` secret for zenoss user.

- **Redis**: Official `redis:7.0-alpine` (pre-existing 6.9.0 manifest kept).
  Cache-only, no PVC (readiness probe updated to `redis-cli ping`).

- **RabbitMQ**: Official `rabbitmq:3.11-management` (pre-existing 6.9.0
  manifest kept). Same /zenoss vhost and zenoss user.

- **Memcached**: New in infrastructure tier vs 6.3.2 reference which put it
  in platform. Two instances: main (1GB ZODB cache) + session (256MB
  Zope sessions).

- **Solr**: `solr:6.6` in SolrCloud mode with external ZooKeeper.
  **Notable**: `zenoss_model` configset is NOT pre-uploaded — the 6.8.0
  zenoss-core image does not contain it as static files. `zenoss.modelindex`
  creates the collection dynamically at ZenHub startup via Solr's
  managed-schema. Platform tier's `wait-for-solr` initContainer must
  check Solr HTTP API (not zenoss_model collection).

- **ZooKeeper**: `zookeeper:3.8`. Same as 6.3.2 reference (Solr coordination
  only, NOT HBase ZooKeeper).

- **VictoriaMetrics**: Same as 6.3.2 reference. Exposes opentsdb-writer and
  opentsdb-reader Services for Zenoss metric pipeline. HTTP listens on
  all interfaces (readiness probe via pod IP works, localhost unreliable
  in scratch-based image).

## Architecture Deviations

None. All decisions follow ARCHITECTURE-PRINCIPLES.md.

## Cleanup Performed

Deleted 6.9.0 artifacts:
- core/infrastructure/mariadb-events.yaml
- core/infrastructure/mariadb-model.yaml
- core/infrastructure/zodb.yaml
- k8s: StatefulSets (mariadb-events, mariadb-model, zodb)
- k8s: PVCs (data-mariadb-events-0, data-mariadb-model-0, data-zodb-0)
- k8s: ConfigMap (mariadb-events-config)

Updated configmap.yaml from 6.9.0 ZEO architecture to 6.8.0 RelStorage
architecture with single MariaDB, Memcached, Solr, ZooKeeper, VictoriaMetrics.

## Next Tier

Platform tier: `core/platform/`
- zenhub, zenhubworker, zeneventserver, zeneventd, zenactiond, zenjobs,
  metricconsumer, centralquery, metricshipper, zope
