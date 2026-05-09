# Zenoss Core 6.8.0 — Kubernetes Deployment

## Project Goal

Deploy Zenoss Core 6.8.0 on Kubernetes (k3s) using images built by the
[xeenose](https://github.com/zensaiello/xeenose/tree/zenoss-6.8.0) project.
This replaces the original Control Center orchestrator with standard Kubernetes
primitives.

Zenoss 6.8.0 is the last complete on-premise release with a full metrics
pipeline, event processing stack, and model catalog. See the xeenose repo
for context on why 6.8.0 was chosen over 6.9.0.

## Cluster

- Distribution: k3s
- Node: Hetzner CPX42 (8 vCPU, 16GB RAM, 320GB SSD)
- OS: Ubuntu 22.04 LTS
- Namespace: zenoss
- Branch: `zenoss-6.8.0`

## Architecture

Three tiers plus an independently deployable collector:

```
core/
  infrastructure/   # MariaDB, Redis, RabbitMQ, Memcached x2,
                    # Solr, ZooKeeper, VictoriaMetrics

  platform/         # zenhub, zenhubworkers, zeneventserver (ZEP),
                    # zeneventd, zenactiond, zenjobs, zope,
                    # MetricConsumer, CentralQuery, MetricShipper

  collector/        # zenping, zenperfsnmp, zenprocess, zenstatus,
                    # zenmodeler, zensyslog, zentrap, zencommand,
                    # zenpython, zminion,
                    # collectorredis, MetricShipper
```

The collector tier is a first-class deployment unit. The `localhost` collector
runs co-located with the platform. Additional named collectors can be deployed
independently against the same platform from separate clusters.

For the full data pipeline architecture see `ARCHITECTURE-PRINCIPLES.md`
and the xeenose `docs/ARCHITECTURE.md`.

## Images Required

All Zenoss images must be built from the xeenose repo (`zenoss-6.8.0` branch)
and imported into k3s before deploying:

```bash
# Build on the xeenose VM, then import
docker save zenoss-local/zenoss-core:6.8.0 | k3s ctr images import -
docker save zenoss-local/zenoss-product-base:6.8.0 | k3s ctr images import -
```

Official images (mariadb, rabbitmq, redis, etc.) pull from Docker Hub normally.

## Directory Structure

```
zenoss-k8s/
├── README.md                     # This file
├── ARCHITECTURE-PRINCIPLES.md    # Design principles and gotchas
├── configmap.yaml                # All non-sensitive configuration
├── secrets.yaml                  # Credentials (gitignored — apply manually)
└── core/
    ├── infrastructure/
    │   ├── mariadb.yaml
    │   ├── redis.yaml
    │   ├── rabbitmq.yaml
    │   ├── memcached.yaml
    │   ├── solr.yaml
    │   ├── zookeeper.yaml
    │   └── victoriametrics.yaml
    ├── platform/
    │   ├── zenhub.yaml
    │   ├── zeneventserver.yaml
    │   ├── zeneventd.yaml
    │   ├── zenactiond.yaml
    │   ├── zenjobs.yaml
    │   ├── metricconsumer.yaml
    │   ├── centralquery.yaml
    │   ├── metricshipper.yaml
    │   └── zope.yaml
    └── collector/
        ├── collectorredis.yaml
        ├── metricshipper.yaml
        ├── zenping.yaml
        ├── zenperfsnmp.yaml
        ├── zenprocess.yaml
        ├── zenstatus.yaml
        ├── zenmodeler.yaml
        ├── zensyslog.yaml
        ├── zentrap.yaml
        ├── zencommand.yaml
        ├── zenpython.yaml
        └── zminion.yaml
```

## Deployment

### 1. Prerequisites

```bash
# Create namespace
kubectl create namespace zenoss

# Apply base configuration (configmap first, then secrets)
kubectl apply -f configmap.yaml
kubectl apply -f secrets.yaml   # manually — gitignored
```

### 2. Infrastructure Tier

```bash
kubectl apply -f core/infrastructure/
# Wait for all pods Running before continuing
kubectl get pods -n zenoss -L tier -w
```

Validate:
```bash
kubectl exec -n zenoss mariadb-0 -- mysqladmin ping
kubectl exec -n zenoss redis-0 -- redis-cli ping
kubectl exec -n zenoss zookeeper-0 -- sh -c "echo ruok | nc localhost 2181"
```

### 3. Platform Tier

```bash
kubectl apply -f core/platform/
kubectl get pods -n zenoss -L tier -w
```

Note: First boot of `zope` runs `configure-zenoss.sh` which executes
`zenbuild`, `zenmigrate`, and ZenPack installation. This takes 5-10 minutes.
The `.configured` flag is written to the `zope-var` PVC on completion —
subsequent restarts skip this step.

Validate:
```bash
# ZEP heartbeat
kubectl exec -n zenoss deployment/zope -- \
    curl -sf http://zeneventserver.zenoss.svc.cluster.local:8084/zeneventserver/api/1.0/heartbeats

# Zope UI
curl -sf http://<node-ip>:30800/zport/dmd
```

### 4. Collector Tier (localhost)

```bash
kubectl apply -f core/collector/
kubectl get pods -n zenoss -L tier -w
```

### 5. Post-Deployment

Run from inside the Zope pod after all tiers are up:

```bash
kubectl exec -n zenoss deployment/zope -it -- /bin/bash

# Toolbox checks
findposkeyerror -f
zenrelationscan -f
zencatalogscan -f
zodbscan
zenossdbpack

# Reindex Solr (first boot only — do NOT re-run on existing data)
zencatalog run --createcatalog --forceindex --workers 2
```

## Rebuild From Scratch

```bash
kubectl delete namespace zenoss
kubectl create namespace zenoss
kubectl apply -f configmap.yaml
kubectl apply -f secrets.yaml
kubectl apply -f core/infrastructure/
# wait for infrastructure Running
kubectl apply -f core/platform/
# wait for platform Running (zope first-run takes 5-10 min)
kubectl apply -f core/collector/
```

## Deploying a Remote Collector

A named collector (e.g. for a remote datacenter) uses the same manifests
with a different ConfigMap pointing at the remote platform:

```bash
# Create a collector-specific configmap with platform endpoints
# pointing at the remote platform's LoadBalancer/external IPs
kubectl apply -f collector-configs/datacenter-a-configmap.yaml
kubectl apply -f core/collector/
```

The collector name in Zenoss must match the name configured in the collector
deployment. See `ARCHITECTURE-PRINCIPLES.md` for the collector design
principles.

## Key Configuration

The `zenoss-config` ConfigMap controls all inter-service connections.
The `zenoss-secrets` Secret holds all credentials.

Critical keys:
- `ZODB_HOST` — MariaDB host for RelStorage
- `ZEP_DB_HOST` — MariaDB host for ZEP
- `AMQP_HOST` — RabbitMQ
- `REDIS_HOST` — central Redis (ZODB cache)
- `ZENHUB_HOST` — ZenHub broker
- `CONTROLPLANE_CONSUMER_URL` — MetricConsumer endpoint for collector metric shipping
- `metric-url` in global.conf — CentralQuery endpoint for UI graph queries

## Reference

- xeenose repo (image builds): https://github.com/zensaiello/xeenose
- Zenoss prodbin source: https://github.com/zenoss/zenoss-prodbin
- Zenoss docs: https://docs.zenoss.com/rm/
