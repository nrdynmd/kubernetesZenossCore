# Tier: Infrastructure — Completion Report (Zenoss 6.9.0)

## Services Completed

| Service | K8s Type | Image | Status |
|---|---|---|---|
| mariadb-model | StatefulSet | mariadb:10.6 | Running 1/1 |
| mariadb-events | StatefulSet | mariadb:10.6 | Running 1/1 |
| redis | StatefulSet | redis:7.0-alpine | Running 1/1 |
| rabbitmq | StatefulSet | rabbitmq:3.11-management | Running 1/1 |
| zodb | StatefulSet | zenoss-local/zenoss-product-base:6.9.0 | Running 1/1 |

---

## Validation Results

```
kubectl exec -n zenoss mariadb-model-0  -- mysqladmin ping  → mysqld is alive
kubectl exec -n zenoss mariadb-events-0 -- mysqladmin ping  → mysqld is alive
kubectl exec -n zenoss redis-0          -- redis-cli ping   → PONG
kubectl exec -n zenoss rabbitmq-0       -- rabbitmqctl list_vhosts → /zenoss
kubectl exec -n zenoss zodb-0           -- python -c "import socket; ..."  → ZEO port 8100 OK
```

---

## Key Discoveries and Decisions

### MariaDB (both instances)

**MYSQL_* vs MARIADB_* env vars:**
mariadb:10.6 entrypoint requires `MARIADB_*` prefix env vars, not `MYSQL_*`.
The `MYSQL_*` variants are technically still supported in some versions but
the 10.6.25 image entrypoint checks only for `MARIADB_ROOT_PASSWORD` etc.
Use `MARIADB_DATABASE`, `MARIADB_USER`, `MARIADB_PASSWORD`, `MARIADB_ALLOW_EMPTY_ROOT_PASSWORD`.

**Empty root password:**
The `zenoss-secrets` Secret has `MARIADB_MODEL_ROOT_PASSWORD` and
`MARIADB_EVENTS_ROOT_PASSWORD` set to empty strings. MariaDB 10.6 rejects
an empty `MARIADB_ROOT_PASSWORD` value. Solution: use
`MARIADB_ALLOW_EMPTY_ROOT_PASSWORD: "yes"` (matches original CC deployment
where root had no password, localhost only).

**No bootstrapping initContainer:**
Unlike 6.3.2 (which used `zenoss/core_6.3` with pre-baked databases),
`mariadb:10.6` initializes from scratch using env vars. No initContainer
needed — the entrypoint handles database and user creation.

**mariadb-events: log_bin_trust_function_creators:**
ZEP schema migrations create stored functions and require this setting.
Mounted via ConfigMap at `/etc/mysql/conf.d/zenoss.cnf` (mariadb:10.6
reads all `.cnf` files from `/etc/mysql/conf.d/` automatically).

### Redis

**No PVC:** Redis is cache-only in this deployment. `--save ""` disables
RDB persistence. This is intentional — data does not need to survive pod restarts.

**Bind override via CLI:** `redis-server --bind 0.0.0.0 --save ""` avoids
the need for a ConfigMap-mounted redis.conf.

**Alpine image:** `redis:7.0-alpine` has no bash. The readiness/liveness
probes use `redis-cli ping` directly (no shell wrapper needed).

### RabbitMQ

**PostStartHookError on first start:** The postStart lifecycle hook that
sets `/zenoss` vhost permissions (`rabbitmqctl set_permissions`) runs
immediately after container start. If RabbitMQ isn't fully initialized,
the hook fails and Kubernetes kills the container. On the second start,
RabbitMQ initializes faster (PVC already has state) and the hook succeeds.
Pod stabilizes at 1/1 Running with 1 restart. This is acceptable behavior.

**nc not available:** `rabbitmq:3.11-management` (Debian-based) does not
include `nc` in the default image. Health probes use `tcpSocket` on port
5672, which is handled natively by kubelet without any binary in the container.

**Known gotcha (carried forward):** Do NOT use `rabbitmq-diagnostics` in
initContainers in other pods to check RabbitMQ health — it does not work
as a remote check. Use `busybox:1.36` with `nc -z rabbitmq 5672` instead.

### ZEO Server (zodb)

**runzeo path:** The `runzeo` binary in `zenoss-local/zenoss-product-base:6.9.0`
is at `/usr/local/bin/runzeo`, not `/opt/zenoss/bin/runzeo` as initially assumed.
The handoff spec was written without verifying the actual image path.

**nc not in image:** The zenoss-product-base image does not have `nc`.
The tcpSocket probe on port 8100 works without it (kubelet handles tcpSocket
natively). Validated connectivity via:
```python
python -c "import socket; s=socket.socket(); s.connect(('localhost',8100)); print('OK'); s.close()"
```

**No Zenoss config needed:** ZEO server (`runzeo`) is a pure ZODB server.
It does not read `global.conf`, does not need the `zenoss-config` ConfigMap,
and does not need `configure-zenoss.sh`. Only the `-f` and `-a` flags required.

**fix-permissions initContainer:** `zenoss-product-base` runs as uid 1337
(zenoss user). The PVC is provisioned with root ownership. The
`fix-permissions` initContainer (busybox, runAsUser: 0) chowns `/zodb-data`
to `1337:1206` before `runzeo` starts.

---

## Persistent Storage

| PVC | Size | Mount | Service |
|---|---|---|---|
| data-mariadb-model-0 | 20Gi | /var/lib/mysql | mariadb-model |
| data-mariadb-events-0 | 20Gi | /var/lib/mysql | mariadb-events |
| data-rabbitmq-0 | 10Gi | /var/lib/rabbitmq | rabbitmq |
| data-zodb-0 | 20Gi | /zodb-data | zodb |

Redis has no PVC (ephemeral cache).

---

## Do-Not-Repeat (for platform tier)

- Use `MARIADB_*` env vars with mariadb:10.6, not `MYSQL_*`
- Check actual binary paths inside images before writing commands in manifests
  (runzeo was at `/usr/local/bin/`, not `/opt/zenoss/bin/`)
- Do not use `nc` in exec probes for rabbitmq or zenoss-product-base images —
  neither has it; use `tcpSocket` probes instead
- The StatefulSet controller may recreate pods from an old revision if you
  delete a pod and apply simultaneously — delete pod AFTER the apply confirms
  the StatefulSet is updated

---

## Next Tier: Platform

Services to implement in `core/platform/`:
- zep
- zenhub
- zenhubworker (default + adminsvc pools)
- zeneventd
- zenactiond
- zenjobs
- zope

Investigate before writing manifests:
1. ZEP startup — `zenoss-zep` image has `start-zep.sh`, verify env var mapping
2. Zenhub startup command and pool flag syntax
3. configure-zenoss.sh invocation sequence for supervisord-managed services
4. Which services need `enableServiceLinks: false`
