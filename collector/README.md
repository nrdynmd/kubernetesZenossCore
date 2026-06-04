# Collector Tier

One instance of this tier exists per collector host. A collector host is any
host that runs Zenoss collection daemons — it can be in-cluster (same namespace)
or remote (separate host connecting to the central platform via network).

## Services

| Service | Manifest | Type | Role |
|---|---|---|---|
| collectorredis | collectorredis.yaml | StatefulSet | Per-collector metric buffer (Redis) |
| MetricShipper | metricshipper.yaml | Deployment | Drains collectorredis → MetricConsumer |
| zenping | zenping.yaml | Deployment | ICMP ping collector |
| zencommand | zencommand.yaml | Deployment | Command-based check executor |
| zenmodeler | zenmodeler.yaml | Deployment | Device model collection (SNMP, WMI) |
| zenperfsnmp | zenperfsnmp.yaml | Deployment | SNMP performance metric collector |
| zenprocess | zenprocess.yaml | Deployment | Process monitoring collector |
| zenpython | zenpython.yaml | Deployment | Python-based monitoring (PythonCollector) |
| zenstatus | zenstatus.yaml | Deployment | TCP/IP status checker |
| zensyslog | zensyslog.yaml | Deployment | Syslog receiver (UDP 514) |
| zentrap | zentrap.yaml | Deployment | SNMP trap receiver (UDP 162) |
| zminion | zminion.yaml | Deployment | Celery worker for distributed jobs |

## Collector Design

Each collector host has its own Redis buffer (`collectorredis`) and its own
MetricShipper instance. This isolates collector metric queuing from the platform
tier and allows each collector to scale independently.

```
collector daemon (zenping, zenperfsnmp, etc.)
        ↓  (writes device metrics)
collectorredis (per-collector Redis buffer, list key: metrics)
        ↓
MetricShipper(collector)  (reads from collectorredis)
        ↓
MetricConsumer (WebSocket, central platform)
        ↓
opentsdb-proxy → VictoriaMetrics
```

The platform `MetricShipper` reads only from central redis (platform daemon health
metrics). The two pipelines never share a queue.

## ConfigMap: `zenoss-collector-config`

Every collector pod reads its configuration from a ConfigMap named
`zenoss-collector-config`. This ConfigMap contains:

| Key | Purpose |
|---|---|
| `ZENHUB_HOST` | Address of the ZenHub service |
| `ZENHUB_PORT` | ZenHub PB protocol port (8789) |
| `CONTROLPLANE_CONSUMER_URL` | MetricConsumer endpoint for daemon health metrics |
| `CONTROLPLANE` | Must be `"1"` — enables MetricConsumer health metric reporting |
| `COLLECTOR_NAME` | Collector identity (matches `--monitor` flag) |
| `global.conf` | Full global.conf override routing redis to collectorredis |
| `metricshipper.yaml` | MetricShipper config (redisurl + consumerurl) |

The `global.conf` key is critical — it overrides the platform `global.conf`
to set `redis-host` and `redis-url` to `collectorredis` instead of central redis.
Without this, collector daemons write metrics to the wrong Redis instance.

## In-Cluster (Localhost) Deployment

The included `configmap-collector.yaml` is pre-configured for the localhost
collector running inside the same Kubernetes cluster:

```bash
kubectl apply -f collector/configmap-collector.yaml
kubectl apply -f collector/
```

The `COLLECTOR_NAME` is `localhost` — matching the default collector configured
in the Zenoss model (`dmd.Monitors.Performance.localhost`).

## Remote Collector Deployment

For a collector on a separate host (outside the Kubernetes cluster):

1. Copy `configmap-collector-example.yaml` from the repo root
2. Fill in all `<...>` placeholder values with externally reachable addresses
3. Apply the ConfigMap: `kubectl apply -f configmap-collector-<name>.yaml`
4. Deploy the collector manifests pointing to the remote host's services

ZenHub must be accessible from the remote host on port 8789
(expose via NodePort or LoadBalancer).

## Adding a New Collector Daemon

Follow the pattern in `zenping.yaml`:

1. Use `zenoss/core_6.3:6.3.2_1` as the image
2. Mount `global.conf` from `zenoss-collector-config` (not `zenoss-config`)
3. Set `ZENHOME`, `ZENOSS_DAEMON=1`, `CONTROLPLANE=1`, `CONTROLPLANE_CONSUMER_URL`,
   and `COLLECTOR_NAME` env vars from `zenoss-collector-config`
4. Run: `/opt/zenoss/bin/<daemon> run -c --logfileonly --monitor ${COLLECTOR_NAME}`
5. Add a `wait-for-zenhub` initContainer (nc -z check on port 8789)
6. Label with `app.kubernetes.io/name: <daemon>` and `tier: collector`

See `CONTRIBUTING.md` for the full pattern with all required fields.

## Metric Pipeline Verification

```bash
# Confirm collectorredis is receiving metrics from collectors
kubectl exec -n zenoss statefulset/collectorredis -- \
  redis-cli llen metrics
# → Should be non-zero while collectors are active, draining to near-zero

# Confirm MetricShipper is consuming
kubectl logs -n zenoss -l app.kubernetes.io/name=metricshipper-collector --tail=5

# Confirm VictoriaMetrics is receiving
kubectl exec -n zenoss statefulset/victoriametrics -- \
  wget -qO- http://localhost:8428/metrics | grep vm_rows_inserted_total
```
