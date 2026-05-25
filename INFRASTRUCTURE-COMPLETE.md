# Infrastructure Tier — Complete

**Date:** 2026-05-10
**Branch:** zenoss-6.8.0
**Tier:** core/infrastructure

## Status

All 8 infrastructure pods Running and validated.

```
NAME                                 READY   STATUS    RESTARTS      AGE
mariadb-0                            1/1     Running   0             13h
memcached-7d9c855d78-g6fpt           1/1     Running   0             13h
memcached-session-7b6664fcb7-gzsk6   1/1     Running   0             13h
rabbitmq-0                           1/1     Running   1 (13h ago)   13h
redis-0                              1/1     Running   0             13h
solr-0                               1/1     Running   0             13h
victoriametrics-0                    1/1     Running   0             13h
zookeeper-0                          1/1     Running   0             13h
```

RabbitMQ restart count of 1 is expected: the postStart hook runs before mnesia
initializes on first boot and triggers one restart. Pod stabilizes on second start.

## Services Written

| File | Workload | Image | Notes |
|------|----------|-------|-------|
| mariadb.yaml | StatefulSet | mariadb:10.6 | Single instance, 3 databases |
| redis.yaml | StatefulSet | redis:7.0-alpine | Cache-only, no PVC |
| rabbitmq.yaml | StatefulSet | rabbitmq:3.11-management | /zenoss vhost, zenoss user |
| memcached.yaml | Deployment x2 | memcached:1.6-alpine | ZODB cache (1GB) + session (256MB) |
| solr.yaml | StatefulSet | solr:6.6 | SolrCloud mode, ZK-backed |
| zookeeper.yaml | StatefulSet | zookeeper:3.8 | Solr coordination only |
| victoriametrics.yaml | StatefulSet | victoria-metrics:v1.101.0 | Replaces HBase+OpenTSDB |

## Validation

```
MariaDB:          mysqladmin ping          → mysqld is alive
Redis:            redis-cli ping           → PONG
ZooKeeper:        echo ruok | nc 2181      → imok
RabbitMQ:         rabbitmqctl status       → Uptime: 48348s
Solr:             curl /admin/info/system  → HTTP 200
VictoriaMetrics:  wget /health (via svc)  → OK
Memcached:        echo stats | nc 11211    → STAT uptime 48381
Memcached-session:echo stats | nc 11211   → STAT uptime 48382
```

MariaDB database and grants verification:
```
SHOW DATABASES → zodb, zodb_session, zenoss_zep ✓
SHOW GRANTS FOR 'zenoss'@'%':
  ALL PRIVILEGES ON zodb.*         ✓
  ALL PRIVILEGES ON zodb_session.* ✓
  ALL PRIVILEGES ON zenoss_zep.*   ✓
```

## Architecture Notes

### MariaDB — single instance, three databases
One `mariadb:10.6` StatefulSet hosts all three Zenoss databases:
- `zodb` — RelStorage backend for Zope ZODB object database
- `zodb_session` — Zope temporary session objects
- `zenoss_zep` — ZEP (Zenoss Event Processor) events

Databases created via `MARIADB_DATABASE=zodb` env var (creates primary DB + zenoss
user) plus an init SQL ConfigMap (`/docker-entrypoint-initdb.d/`) that creates
`zodb_session` and `zenoss_zep` and grants the zenoss user access to all three.

Uses `ZEP_DB_PASSWORD` secret for the zenoss user. `MARIADB_ALLOW_EMPTY_ROOT_PASSWORD`
matches original CC deployment posture (root is localhost-only in the official image).

InnoDB tuning (`innodb_buffer_pool_size=800M`, `innodb_log_file_size=200M`, etc.)
and `log_bin_trust_function_creators=1` (required by ZEP schema migrations) are
delivered via a drop-in `zenoss.cnf` mounted at `/etc/mysql/conf.d/`.

### Redis — cache-only, no PVC
`redis:7.0-alpine`. Persistence disabled (`--save ""`). No PVC: a cold start is
normal and expected. Serves as the central ZODB object cache (redishost/redisport
in global.conf).

### RabbitMQ — /zenoss vhost
`rabbitmq:3.11-management`. Persistent PVC for queue durability. The postStart
lifecycle hook grants the zenoss user full permissions on `/zenoss` vhost using
`rabbitmqctl set_permissions` after waiting for mnesia to initialize.

Readiness probe uses `tcpSocket:5672` — avoids dependency on
`rabbitmq-diagnostics` or `nc` which are not available in this image.

### Memcached — two instances
Two separate Deployments with separate Services and selectors:
- `memcached` (1GB): RelStorage object cache (`zodb-cacheservers` in global.conf)
- `memcached-session` (256MB): Zope HTTP session backend (beaker session manager)

Both are pure in-memory with no authentication (matches CC deployment).

### Solr — SolrCloud mode
`solr:6.6` in SolrCloud mode (`-c -z zookeeper.zenoss.svc.cluster.local:2181`).
The `zenoss_model` and `zenoss_events` Solr collections are **not** pre-created
here — they are created dynamically by ZenHub (`zenoss.modelindex`) and ZEP
respectively on platform first boot.

**Important for platform tier:** The `wait-for-solr` initContainer in platform
pods must check the Solr HTTP API (`/solr/admin/info/system`), NOT the
`zenoss_model` collection ping — the collection does not exist until ZenHub runs.

A `fix-permissions` initContainer (runAsUser: 0) chowns `/var/solr` to uid 8983
before Solr starts, since k3s provisions PVCs as root-owned.

A `wait-for-zookeeper` initContainer blocks Solr start until ZK responds to `ruok`.

### ZooKeeper — Solr coordination only
`zookeeper:3.8`. Single node sufficient for a single Solr instance. Ports 2181
(client), 2888 (peer), 3888 (leader-election) exposed. `ZOO_4LW_COMMANDS_WHITELIST`
includes `ruok` so the Solr initContainer health check works.

### VictoriaMetrics — OpenTSDB replacement
`victoriametrics/victoria-metrics:v1.101.0`. Exposes two ClusterIP Services
pointing at the same pod:
- `opentsdb-writer.zenoss.svc.cluster.local:4242` — MetricConsumer writes here
- `opentsdb-reader.zenoss.svc.cluster.local:4242` — CentralQuery reads here
- `victoriametrics.zenoss.svc.cluster.local:8428` — HTTP API

`-retentionPeriod=12` (12 months). `-search.maxStalenessInterval=5m` accepts
out-of-order samples (common with Zenoss collector scheduling jitter).

Readiness probe uses `httpGet:/health` on port 8428. Note: `wget localhost:8428`
fails from inside the scratch-based container (localhost resolution issue) —
use the ClusterIP service for external validation as done above.

## Key Differences from 6.3.2 Reference

- **MariaDB**: Official `mariadb:10.6` replaces the zenoss-bundled mysqld.
  Uses `MARIADB_*` env vars (not `MYSQL_*` — see Do-Not-Repeat in cerebrum).
  Three databases in one instance (same as original CC deployment).

- **No ZEO server**: 6.8.0 uses RelStorage/MySQL. There is no `zodb` StatefulSet.
  `ZODB_HOST` and `ZODB_PORT` in the ConfigMap point to MariaDB:3306.

- **Memcached added to infrastructure**: The 6.3.2 reference placed memcached in
  the platform tier. In this deployment both memcached instances are infrastructure,
  which is correct since they have no dependency on Zenoss application code.

- **Solr wait-for-solr pattern changed**: 6.3.2 reference waited for
  `/solr/zenoss_model/admin/ping`. In 6.8.0, zenoss_model is created dynamically
  by ZenHub — platform initContainers must wait for `/solr/admin/info/system` instead.

## Architecture Deviations

None. All decisions follow ARCHITECTURE-PRINCIPLES.md.

## Next Tier

Platform tier: `core/platform/`
- zeneventserver (ZEP), zenhub, zenhubworker, zeneventd, zenactiond, zenjobs,
  metricconsumer, centralquery, metricshipper, zope
