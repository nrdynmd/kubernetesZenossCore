# Infrastructure Tier — Completion Report (core/infrastructure/)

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
Instead, `rabbitmq.yaml` (both `core/infrastructure/` and `01-infrastructure/`) updated to
reference `key: AMQP_PASSWORD` (uppercase), matching the key defined in `secrets.yaml` and
consistent with all other uppercase Secret keys. No manual `kubectl patch` needed on future
cluster rebuilds.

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

## Directory Structure Applied

```
core/infrastructure/
  mariadb.yaml          StatefulSet + PDB + Service (ClusterIP + headless)
  redis.yaml            StatefulSet + PDB + Service (ClusterIP + headless)
  rabbitmq.yaml         StatefulSet + PDB + Service (ClusterIP + headless)
  memcached.yaml        Deployment×2 + PDB×2 + Service×2 (memcached + memcached-session)
  zookeeper.yaml        StatefulSet + PDB + Service (ClusterIP + headless)
  solr.yaml             StatefulSet + PDB + Service (ClusterIP + headless)

core/ also includes:
  (no platform/ applied yet — see next tier)
```

VictoriaMetrics (`victoriametrics.yaml`) was placed in `core/infrastructure/` rather
than a separate `data/` directory. It is applied alongside infrastructure.

---

## Apply Sequence (fresh namespace)

```bash
kubectl apply -f configmap.yaml
kubectl apply -f secrets.yaml       # apply manually — gitignored
kubectl apply -f core/infrastructure/
```

Wait for all pods to reach 1/1 Running (~2-3 minutes). Then validate.
