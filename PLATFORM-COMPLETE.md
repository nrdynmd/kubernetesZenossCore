# Platform Tier — Complete

**Date:** 2026-05-25
**Branch:** zenoss-6.8.0
**Tier:** core/platform

## Status

All 8 platform pods Running and validated. Full stack (16 pods) is healthy.

```
NAME                                    READY   STATUS    RESTARTS        AGE
mariadb-0                               1/1     Running   0               15d
memcached-7d9c855d78-g6fpt              1/1     Running   0               15d
memcached-session-7b6664fcb7-gzsk6      1/1     Running   1 (3d ago)      15d
rabbitmq-0                              1/1     Running   1 (15d ago)     15d
redis-0                                 1/1     Running   1 (3d ago)      15d
solr-0                                  1/1     Running   0               15d
victoriametrics-0                       1/1     Running   0               15d
zookeeper-0                             1/1     Running   1 (3d ago)      15d
zenactiond-cb6ccb8f9-g7jkp              1/1     Running   0               15d
zeneventd-7769456985-22fhr              1/1     Running   0               21h
zeneventserver-0                        1/1     Running   1 (3d ago)      14d
zenhub-0                                1/1     Running   293 (21h ago)   46h
zenhubworker-adminsvc-bf5f49dcb-24mhm   1/1     Running   0               19h
zenhubworker-default-5c7bf597c9-q8tq4   1/1     Running   0               19h
zenjobs-84b5bd6ff5-chjg9                1/1     Running   0               5m
zope-f57d65c84-4n8zk                    1/1     Running   0               20h
```

**zenhub-0 restart count (293):** Pre-existing condition from iterative debugging
during this session. The pod is healthy and stable — all restarts are historical.
A fresh deploy from scratch will show 0.

## Services Written

| File | Workload | Notes |
|------|----------|-------|
| zeneventserver.yaml | StatefulSet | ZEP embedded in zenoss-core at /opt/zeneventserver/ |
| zenhub.yaml | StatefulSet | XML-RPC :8789 + PB :9988; headless svc for stable DNS |
| zenhubworker.yaml | Deployment x2 | adminsvc (run adm) + default (run default) |
| zeneventd.yaml | Deployment | Event transformation daemon |
| zenactiond.yaml | Deployment | Alert/notification trigger daemon |
| zenjobs.yaml | Deployment | Celery worker pool for async jobs |
| zope.yaml | Deployment + PVC | UI; first-run init via zodb-bootstrap initContainer |

## Fixes Required

### zeneventserver
- **ZEP embedded in zenoss-core**: No separate ZEP image used. ZEP 2.6.1 lives at
  `/opt/zeneventserver/` inside `zenoss-local/zenoss-core:6.8.0`.
- **Start command**: `exec /opt/zeneventserver/start-zep.sh` (not a Zenoss daemon
  script — ZEP is a standalone Jetty webapp).

### zenhub
- **hubpasswd persistence**: ZenHub authenticates workers via
  `/opt/zenoss/etc/hubpasswd` (colon-delimited `user:password` flat file, NOT ZODB).
  This file is not created by configure-zenoss.sh. Workaround: added
  `echo "admin:${ZENOSS_ADMIN_PASSWORD}" > ${ZENHOME}/etc/hubpasswd` to the startup
  command so the file is created on every container start. The file was initially
  written via `kubectl exec` (ephemeral fix); the permanent fix is in the startup
  command in zenhub.yaml.
- **hubhost/hubport option dest mismatch**: zenhubworker.py reads options as
  `self.options.hubhost` / `self.options.hubport` but global.conf used different
  key names. Fixed in image (global.conf.tpl updated). xeenose change.

### zenhubworker
- **Worklist is a positional argument**: `zenhubworker.py` reads the worklist from
  `self.args[0]` — it is NOT a `--flag`. Correct syntax: `zenhubworker run adm`
  and `zenhubworker run default`.
- **Worklist name is `adm`, not `adminsvc`**: ZenHub registers executors as
  `default`, `adm`, `event`. Using `adminsvc` caused
  `worker asked to resign from unknown worklist adminsvc`. Fixed to `run adm`.

### zenjobs
- **`zenjobs run` is invalid**: In 6.8.0, `zenjobs` is a pure Celery entry point
  (`Products.Jobber.bin.main()`). The `run` subcommand from the 6.3.2 shell wrapper
  does not exist. Correct subcommand: `worker`.
- **`--logfile` is a config selector, not a file path**: `log.py` uses `--logfile`
  to select a logging config dict (`"zenjobs"`, `"beat"`, `"configcache_builder"`).
  Passing a file path causes a `KeyError`. Correct value: `--logfile=zenjobs`.
- **Celery 3.x vs 4.x config key mismatch**: `ZenCeleryConfig` uses `broker_url`
  (lowercase, Celery 4.x style) but Celery 3.1.26 expects `BROKER_URL` (uppercase).
  The broker config is silently ignored; Celery falls back to
  `amqp://guest@127.0.0.1:5672//`. Fix: pass `--broker` explicitly on the command
  line using pod env vars from the ConfigMap/Secret.
- **Missing `zenjobs_log_levels.conf`**: `_LogLevelUpdaterThread.__init__()` calls
  `open(zenjobs_log_levels.conf)` in every worker subprocess. The file does not
  exist in the image. Each subprocess crashes with `IOError`, causing the main
  process to time out on UP messages and exit. Fix: `touch` the file before starting
  the worker.
- **Wrong readiness/liveness probe pattern**: Probes used `pgrep -f zenjobs.py`.
  The process runs as `/opt/zenoss/bin/zenjobs` (no `.py`). Correct pattern:
  `pgrep -f bin/zenjobs`.
- **Memory limit**: 512Mi was insufficient for the Celery worker loading the full
  Zenoss product stack. Increased to 1Gi.

### zope
- **First-run init split across initContainer + main container**: ZODB bootstrap
  (`zenbuild`, `zenmigrate`, ZenPack install) runs in a `zodb-bootstrap`
  initContainer so zenhub can start before zope's main process. The FIRST_RUN_FLAG
  persists in the `zope-var` PVC across restarts.
- **PVC permissions**: k3s provisions PVCs as root-owned. A `fix-permissions`
  initContainer (runAsUser: 0) chowns `/opt/zenoss/var` to uid 1337 (zenoss) before
  Zope starts.

### Image-level fixes (required in zenoss-core:6.8.0 image — xeenose changes)
- **`automat` Python 2 incompatibility**: `automat` uses `inspect.getfullargspec`
  (Python 3 only). Replaced with Python 2-compatible version.
- **`inotify_simple` missing**: Required by `Products/Jobber/log.py` at ZCML load
  time. `python2 -m pip install inotify_simple` added to Dockerfile.
- **`ZenPackLib.load_yaml()` TypeError**: `readonly attribute` error when setting
  class attrs on read-only Zope persistent object classes. Fixed in xeenose build.
- **`zodb.conf` missing**: `ConfigurationError: zodb.conf: No such file or
  directory` — `zodb.conf.tpl` added to etc/ and rendered by configure-zenoss.sh.
- **`transaction` version**: product-base installs transaction 2.x but ZODB 4.x and
  Zenoss 6.8.0 require the 1.x API. Downgraded to `transaction<2.0` in Dockerfile.
- **`Products/Jobber/manager.py` patch**: `transaction.manager.manager` was removed
  in transaction 2.x; patched to `transaction.manager`.
- **Celery `register_task` removed**: Celery 3.1.x removed `app.register_task()`;
  patched to `app.tasks.register()` via sed in Dockerfile.

## Validation

```
Zope UI:          curl -I http://195.201.43.82:30080/zport/dmd   → HTTP 302 ✓
ZEP heartbeat:    wget .../zeneventserver/api/1.0/heartbeats/     → {} ✓
ZenHub port:      nc -z zenhub.zenoss.svc.cluster.local 8789      → open ✓
ZenHub workers:   zenhubworker-adminsvc + zenhubworker-default    → 1/1 Running ✓
zenjobs broker:   transport: amqp://zenoss:**@rabbitmq...:5672//zenoss ✓
zenjobs ready:    celery@zenjobs-* ready.                          ✓
```

## Known Gaps

### MetricConsumer, CentralQuery, MetricShipper — not deployed
These three services are not present in `zenoss-local/zenoss-core:6.8.0`. They
exist as separate service images in Control Center deployments but were not built
as part of this xeenose image assembly. As a result:
- Metrics collected by daemons (zenping, zenperfsnmp, etc.) cannot be written to
  VictoriaMetrics — no MetricConsumer to bridge the collector UDP feed to OpenTSDB.
- CentralQuery (read path) and MetricShipper (collector-side forwarder) are also
  absent.

VictoriaMetrics is deployed and ready to receive data on its OpenTSDB write port
(4242). Deploying the metrics pipeline requires building these three services
separately or finding an alternative bridging mechanism.

### zenhub-0 high restart count
293 restarts accumulated during iterative debugging over this session. The restarts
are all historical (pod is stable). A clean re-deploy from scratch will show 0.

### hubpasswd lost on zenhub pod restart (mitigated)
The hubpasswd fix is now embedded in the startup command in zenhub.yaml —
`echo "admin:${ZENOSS_ADMIN_PASSWORD}" > ${ZENHOME}/etc/hubpasswd` — so
the file is recreated on every container start. This is not elegant but is
persistent across restarts.

## Post-Deployment Steps

1. **Verify Zope login**: Navigate to `http://195.201.43.82:30080/zport/dmd` and
   log in as `admin` / `zenoss` (or whatever `ZENOSS_ADMIN_PASSWORD` is set to).

2. **Deploy collector tier**: `core/collector/` — zenping, zenperfsnmp, zenmodeler,
   etc. The platform is ready to accept collector connections.

3. **Build MetricConsumer/CentralQuery/MetricShipper**: These services need to be
   sourced from the original Control Center image or built separately before the
   full metrics pipeline is functional.

4. **Scale zenhubworkers**: The default deployment has 1 replica each of
   `zenhubworker-adminsvc` and `zenhubworker-default`. Production deployments
   should scale these based on device count and collection load.

5. **ZenPack installation**: ZenPacks.zenoss.PythonCollector, ZenPackLib, and
   LinuxMonitor are pre-installed. Additional ZenPacks can be installed via
   `zenpack --install` from the zope pod.

## Architecture Notes

### ZEP embedded in zenoss-core
Unlike the 6.3.2 reference which assumed a separate ZEP container, 6.8.0 embeds
ZEP 2.6.1 directly in `zenoss-core` at `/opt/zeneventserver/`. The
`zeneventserver.yaml` StatefulSet runs `start-zep.sh` which launches Jetty serving
the ZEP webapp on port 8084. No separate zep image needed or used.

### zenhub StatefulSet vs Deployment
ZenHub is a StatefulSet (`zenhub-0`) to get a stable DNS name
(`zenhub.zenoss.svc.cluster.local`) without requiring a headless Service lookup.
Worker reconnect behavior assumes a stable hostname.

### zope-var PVC
Zope uses a 10Gi PVC (`zope-var`) to persist the FIRST_RUN_FLAG and any
session/cache files that should survive pod restarts. The PVC is provisioned
by k3s local-path. All other platform pods use emptyDir for logs and var.

### Dependency chain (deploy order)
```
infrastructure tier (all up)
  → zeneventserver (ZEP: MariaDB + RabbitMQ)
  → zenhub         (ZEP + Redis + Solr + MariaDB)
  → zenhubworker   (zenhub)
  → zenjobs        (zenhub + MariaDB)
  → zeneventd      (ZEP + RabbitMQ)
  → zenactiond     (ZEP + RabbitMQ)
  → zope           (MariaDB + RabbitMQ + zenhub + ZEP — last)
```

## Architecture Deviations

- **MetricConsumer, CentralQuery, MetricShipper absent**: See Known Gaps above.
  VictoriaMetrics is deployed but the collector-to-TSDB write path is incomplete.

## Next Tier

Collector tier: `core/collector/`
- zenping, zenperfsnmp, zenprocess, zenstatus, zenmodeler, zensyslog,
  zentrap, zencommand, zenpython, zminion, collectorredis, MetricShipper
