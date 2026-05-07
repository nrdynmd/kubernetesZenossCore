# Handoff — Platform Tier (Zenoss 6.9.0)

## Context

Infrastructure tier is complete and validated. All five pods Running:
mariadb-model, mariadb-events, redis, rabbitmq, zodb.

This handoff covers the platform tier: zep, zenhub, and collector-local.
Read INFRASTRUCTURE-COMPLETE.md and HANDOFF-K8S-69.md before starting.

---

## Critical Architecture Discovery

The image was designed as a supervisord monolith, not one-process-per-container.
There are three supervisor conf files in the image:

- `/etc/supervisor/conf.d/zope.conf` — configure-zenoss.sh + zope
- `/etc/supervisor/conf.d/zenhub.conf` — zenhub + zenhubworker_default + zenhubworker_adminsvc
- `/etc/supervisor/conf.d/collectors.conf` — ALL collectors + zeneventd + zenactiond + zenjobs

This means the platform tier is THREE pods, not one-per-daemon:

| Pod | Image | Supervisor conf | Processes inside |
|---|---|---|---|
| `zep` | zenoss-local/zenoss-zep:6.9.0 | none (own entrypoint) | Java ZEP |
| `zenhub` | zenoss-local/zenoss-core:6.9.0 | zenhub.conf | zenhub + 2x zenhubworker |
| `zope` | zenoss-local/zenoss-core:6.9.0 | zope.conf | configure-zenoss.sh → zope |
| `collector-local` | zenoss-local/zenoss-core:6.9.0 | collectors.conf | all daemons |

All zenoss-local images use `imagePullPolicy: Never`.

---

## Supervisor Conf Contents (authoritative)

### zenhub.conf
```
[program:zenhub]
command=/opt/zenoss/bin/zenhub run --workers 4
priority=15

[program:zenhubworker_default]
command=/opt/zenoss/bin/zenhubworker run --workerlist default
priority=16

[program:zenhubworker_adminsvc]
command=/opt/zenoss/bin/zenhubworker run --workerlist adminsvc
priority=17
```

### zope.conf
```
[program:configure]
command=/opt/zenoss/bin/configure-zenoss.sh
autostart=true
autorestart=false
priority=10

[program:zope]
command=/opt/zenoss/bin/runzope
autostart=true
autorestart=true
priority=20
depends_on=configure
```

### collectors.conf
Contains: zeneventd, zenactiond, zenjobs, zenping, zenperfsnmp,
zenprocess, zenstatus, zenmodeler, zensyslog, zentrap, zendisc
All use `<daemon> run` command pattern.

---

## Container Startup Pattern

### supervisord-managed pods (zenhub, zope, collector-local)
Container command: `/entrypoint.sh` (no arguments)
entrypoint.sh with no args falls through to:
`exec /usr/bin/supervisord -c /etc/supervisor/supervisord.conf`
supervisord then loads all conf.d/*.conf files.

**Problem:** supervisord loads ALL conf files — zope.conf, zenhub.conf,
AND collectors.conf will all load in every container. Need to either:
1. Override supervisord.conf to load only the relevant conf file
2. Use `--nodaemon -c /etc/supervisor/conf.d/zenhub.conf` directly
3. Set `autostart=false` via environment for unwanted programs

**Recommended approach:** Pass the specific conf file directly:
```
command: ["/usr/bin/supervisord", "-n", "-c", "/etc/supervisor/conf.d/zenhub.conf"]
```
This starts only the programs in that conf file.

### ZEP pod
Container command: `/opt/zeneventserver/start-zep.sh`
start-zep.sh reads env vars directly:
- `ZEP_DB_HOST` — MariaDB events host
- `ZEP_DB_PORT` — MariaDB events port
- `ZEP_DB_PASSWORD` — via zeneventserver.conf envsubst

**Important:** start-zep.sh does NOT call configure-zenoss.sh.
ZEP reads its config from `/opt/zeneventserver/etc/zeneventserver.conf`
which uses `${VAR:-default}` substitution — but start-zep.sh doesn't
call envsubst on it. Verify whether the Java process reads env vars
directly or if start-zep.sh needs to render the conf first.

Check: `cat /opt/zeneventserver/start-zep.sh` — if it doesn't call
envsubst, add it before the `exec java` line, or mount a pre-rendered
conf via ConfigMap.

---

## Service Specs

### zep
- **Type**: Deployment (stateless Java service, index has PVC)
- **Image**: `docker.io/zenoss-local/zenoss-zep:6.9.0`
- **imagePullPolicy**: Never
- **Port**: 8084
- **PVC**: 10Gi at `/opt/zeneventserver/var/index` (Lucene index)
- **Command**: `/opt/zeneventserver/start-zep.sh`
- **Env vars** (from configmap + secret):
  - `ZEP_DB_HOST` → `mariadb-events.zenoss.svc.cluster.local`
  - `ZEP_DB_PORT` → `3306`
  - `ZEP_DB_PASSWORD` → from secret
  - `AMQP_HOST` → `rabbitmq.zenoss.svc.cluster.local`
  - `AMQP_PORT` → `5672`
  - `AMQP_PASSWORD` → from secret
- **initContainers**:
  - wait-for-mariadb-events: `busybox:1.36`, `nc -z mariadb-events.zenoss.svc.cluster.local 3306`
  - wait-for-rabbitmq: `busybox:1.36`, `nc -z rabbitmq.zenoss.svc.cluster.local 5672`
- **Health check**: `curl -sf http://localhost:8084/zeneventserver/api/1.0/heartbeats`
- **RunAs**: `runAsUser: 0` (ZEP jar runs as root in its image — verify)
- **fix-permissions initContainer**: needed if PVC ownership is wrong for ZEP user

### zenhub
- **Type**: StatefulSet (stable identity, zenhub locks workers to hub instance)
- **Image**: `docker.io/zenoss-local/zenoss-core:6.9.0`
- **imagePullPolicy**: Never
- **Port**: 9988
- **No PVC needed** (zenhub is stateless, workers connect dynamically)
- **Command**: `["/usr/bin/supervisord", "-n", "-c", "/etc/supervisor/conf.d/zenhub.conf"]`
- **Env vars**: full set from configmap (zenhub reads global.conf via configure-zenoss.sh)
  - BUT: zenhub.conf does NOT call configure-zenoss.sh first
  - zenhub needs global.conf rendered before starting
  - Solution: add an initContainer that runs configure-zenoss.sh, or
    mount pre-rendered global.conf via ConfigMap subPath
- **Recommended**: mount global.conf directly from ConfigMap
  (configmap.yaml already has rendered global.conf — but wait, 6.9.0
  configmap does NOT have global.conf pre-rendered, it uses env vars)
  
  **Decision needed**: either add pre-rendered global.conf to ConfigMap,
  or add configure-zenoss.sh as an initContainer for zenhub pod.
  
  initContainer approach:
  ```
  initContainer: configure
    image: zenoss-local/zenoss-core:6.9.0
    command: ["/opt/zenoss/bin/configure-zenoss.sh"]
    volumeMounts: global-conf emptyDir at /opt/zenoss/etc/
  main container:
    volumeMounts: same emptyDir at /opt/zenoss/etc/
  ```

- **initContainers**:
  - configure: runs configure-zenoss.sh, writes global.conf to shared emptyDir
  - wait-for-zodb: `nc -z zodb.zenoss.svc.cluster.local 8100`
  - wait-for-redis: `redis-cli -h redis.zenoss.svc.cluster.local ping`
  - wait-for-rabbitmq: `nc -z rabbitmq.zenoss.svc.cluster.local 5672`
- **Health check**: `tcpSocket port 9988`
- **RunAs**: `runAsUser: 1337, runAsGroup: 1206`
- **enableServiceLinks: false**

### zope
- **Type**: Deployment
- **Image**: `docker.io/zenoss-local/zenoss-core:6.9.0`
- **imagePullPolicy**: Never
- **Port**: 8080
- **PVCs**:
  - 10Gi at `/opt/zenoss/var` — first-run flag + ZODB client cache
  - Mount `zope.conf` from ConfigMap at `/opt/zenoss/etc/zope.conf`
- **Command**: `["/usr/bin/supervisord", "-n", "-c", "/etc/supervisor/conf.d/zope.conf"]`
- **configure-zenoss.sh**: called by supervisord zope.conf automatically (priority 10)
  - Renders global.conf from template using env vars
  - Runs first-run init (zenbuild, zpasswd, zenmigrate, ZenPack install)
  - First-run flag at `/opt/zenoss/var/.configured` — survives pod restarts via PVC
- **Env vars**: full set from configmap + secret (all ZODB_HOST, ZEP_DB_HOST etc.)
- **initContainers**:
  - wait-for-zodb: `nc -z zodb.zenoss.svc.cluster.local 8100`
  - wait-for-mariadb-events: `nc -z mariadb-events.zenoss.svc.cluster.local 3306`
  - wait-for-rabbitmq: `nc -z rabbitmq.zenoss.svc.cluster.local 5672`
  - wait-for-zenhub: `nc -z zenhub.zenoss.svc.cluster.local 9988`
  - wait-for-zep: `curl -sf http://zep.zenoss.svc.cluster.local:8084/zeneventserver/api/1.0/heartbeats`
- **Health check**: `curl -sf http://localhost:8080/zport/dmd`
- **RunAs**: `runAsUser: 1337, runAsGroup: 1206`
- **enableServiceLinks: false**
- **NodePort**: 30980 for external access (match 6.3.2 pattern)
- **First-run**: zenbuild takes 5-10 minutes. Set generous initialDelaySeconds on probes.

### collector-local
- **Type**: Deployment
- **Image**: `docker.io/zenoss-local/zenoss-core:6.9.0`
- **imagePullPolicy**: Never
- **No ports** (collectors connect outbound to zenhub/rabbitmq)
- **No PVC** (perf data at /opt/zenoss/perf — emptyDir acceptable for now)
- **Command**: `["/usr/bin/supervisord", "-n", "-c", "/etc/supervisor/conf.d/collectors.conf"]`
- **Env vars**: full set from configmap
- **Same global.conf problem as zenhub** — needs configure-zenoss.sh run first
  Use same initContainer pattern as zenhub.
- **initContainers**:
  - configure: runs configure-zenoss.sh
  - wait-for-zenhub: `nc -z zenhub.zenoss.svc.cluster.local 9988`
  - wait-for-rabbitmq: `nc -z rabbitmq.zenoss.svc.cluster.local 5672`
  - wait-for-redis: `redis-cli -h redis.zenoss.svc.cluster.local ping`
  - wait-for-zep: `curl -sf http://zep...`
- **RunAs**: `runAsUser: 1337, runAsGroup: 1206`
- **enableServiceLinks: false**
- **Special**: zentrap needs `udp/162`, zensyslog needs `udp/514`
  These require hostPort or a NodePort service if trap/syslog collection needed.
  For initial bring-up, omit hostPort — add later when testing trap/syslog.

---

## Known Issues to Investigate During Implementation

### 1. ZEP conf envsubst
`zeneventserver.conf` uses `${VAR:-default}` syntax but start-zep.sh
may not call envsubst on it. The Java process reads the conf file directly.
If env vars aren't substituted, ZEP will use the literal `${ZEP_DB_HOST:-zep-db}`
string. Verify and fix start-zep.sh if needed — or mount pre-rendered conf
via ConfigMap.

### 2. global.conf rendering for non-Zope pods
Only `zope.conf` supervisor config calls configure-zenoss.sh.
zenhub and collector pods need global.conf rendered from env vars before
daemons start. Use an initContainer that runs configure-zenoss.sh and
writes to a shared emptyDir volume mounted at `/opt/zenoss/etc/`.

### 3. Log files vs stdout
All daemons log to `/opt/zenoss/log/<daemon>.log` not stdout.
`kubectl logs` will show supervisord output, not daemon logs.
Access daemon logs via:
`kubectl exec -n zenoss <pod> -- tail -f /opt/zenoss/log/<daemon>.log`
Consider adding a sidecar or supervisord stdout redirect for better
Kubernetes observability.

### 4. First-run duration
configure-zenoss.sh runs zenbuild + zenmigrate + ZenPack installs on
first boot. This takes 5-10 minutes. Zope will not be ready until this
completes. Set `initialDelaySeconds: 300` on Zope readiness probe for
first boot. The `.configured` flag on the PVC means this only happens once.

### 5. ZEP Lucene index PVC ownership
ZEP runs as a non-root user in the zenoss-zep image. Check the uid:
`docker run --rm zenoss-local/zenoss-zep:6.9.0 id`
Add fix-permissions initContainer if uid is not 0.

---

## Workflow

1. Start with `zep` — simplest, own image, no global.conf dependency
2. Then `zenhub` — needed before collector and zope
3. Then `zope` — first-run init takes longest, start it early
4. Then `collector-local` — needs zenhub and zep running

Commit each pod manifest when it reaches Running state.
Write PLATFORM-COMPLETE.md when all four pods are Running and validated.

### Validation
- ZEP: `curl http://localhost:8084/zeneventserver/api/1.0/heartbeats` from pod
- ZenHub: `kubectl logs -n zenoss zenhub-0` shows "Worker 0 reporting for work"
- Zope: `curl http://<nodeip>:30980/zport/dmd` returns HTTP 200
- Collector: `kubectl exec -n zenoss <pod> -- tail /opt/zenoss/log/zeneventd.log`

---

## Do Not Repeat

- `runAsUser: 1337, runAsGroup: 1206` — NOT 1337 for group
- `enableServiceLinks: false` on all zenoss-core pods
- `imagePullPolicy: Never` on all zenoss-local images
- Do not use `rabbitmq-diagnostics` for remote health checks
- RabbitMQ health checks: `busybox:1.36` with `nc -z host 5672`
- Check actual binary/file paths inside images before writing manifests
  (lesson from runzeo being at /usr/local/bin not /opt/zenoss/bin)
