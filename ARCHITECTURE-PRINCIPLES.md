# Architecture Principles

## Purpose

This document defines the design goals and engineering principles that apply
to every tier of the Zenoss Core 6.8.0 Kubernetes deployment. All manifest
decisions should be evaluated against these principles. When a decision
deviates from a principle, the reason must be documented in the tier
completion report.

---

## Design Goals

### 1. Scalability Without Over-Provisioning
Design every resource to scale up without requiring structural changes.
Deploy at the minimum viable replica count for the current environment.

In practice this means:
- StatefulSets for all stateful services, regardless of current replica count
- Anti-affinity rules on every pod spec — no effect at 1 replica, automatic
  spreading when scaled
- Headless services for all StatefulSets — works correctly at any replica count
- No hardcoded instance counts in config files where avoidable
- Resource requests sized to actual needs, limits set generously

Never make a configuration decision that requires rearchitecting to scale.
A replica count change should be the only action needed to scale a service.

### 2. Production-Grade From Day One
Every manifest is written as if it will run in production.
No shortcuts that require rework later.

In practice this means:
- PodDisruptionBudgets on every StatefulSet and Deployment
- RollingUpdate strategy on every StatefulSet
- Resource requests and limits on every container
- Readiness and liveness probes on every container
- terminationGracePeriodSeconds appropriate for each service
- Anti-affinity rules to prevent co-location of replicas

### 3. Standard Kubernetes Primitives
Use only standard Kubernetes resources. No custom operators, no Helm charts,
no external controllers. Raw manifests that any Kubernetes cluster can apply.

This ensures the migration knowledge is transferable to any Kubernetes
distribution or cloud provider without additional tooling dependencies.

### 4. Version Controlled Configuration
Every configuration decision lives in git. Nothing is configured manually
inside running containers.

The only exception is initial cluster bootstrapping (kubectl apply of
namespace and initial resources). After that, all changes go through:
  1. Edit the manifest file
  2. kubectl apply
  3. git commit

---

## Workload Type Decisions

### Use StatefulSet when:
- Service needs persistent storage that survives pod restarts
- Service requires stable network identity (hostname)
- Service is part of a cluster that uses peer discovery by hostname
- Service startup/shutdown order matters

Examples: MariaDB, Redis, RabbitMQ, Solr, ZooKeeper, collectorredis,
VictoriaMetrics

### Use Deployment when:
- Service is stateless or treats storage as ephemeral
- Any replica is interchangeable with any other
- No stable hostname required

Examples: Memcached, application daemons (zope, zeneventd, zenactiond,
MetricConsumer, CentralQuery, MetricShipper, collector daemons)

### PVC Required when:
- Data must survive pod restarts (databases, message queues, search indexes,
  metric buffers)
- Log data must persist for audit or debugging purposes

### emptyDir appropriate when:
- Data is ephemeral by design (caches, temp files, pid files)
- Sharing data between initContainer and main container

---

## Networking Principles

### Every exported service gets a ClusterIP Service
A pod's IP address changes on restart. Other pods must never connect
directly to pod IPs. Every service that accepts connections from other
pods gets a named ClusterIP Service.

DNS pattern: `<service-name>.zenoss.svc.cluster.local:<port>`

### Every StatefulSet gets a Headless Service
The headless service (clusterIP: None) provides stable per-pod DNS:
`<pod-name>.<headless-service-name>.zenoss.svc.cluster.local`

Required for: ZooKeeper clustering, RabbitMQ Erlang clustering

### No hardcoded IPs anywhere
All inter-service references use ClusterDNS names from the zenoss-config
ConfigMap.

### The CC mux is replaced by direct service references
In Control Center, ALL collector↔platform traffic was tunneled through the
mux on port 22250. In Kubernetes each service connection is direct via
ClusterDNS. There are no virtual endpoints.

### controlplane_consumer is replaced, not omitted
In Control Center, `controlplane_consumer tcp/8444` and `localhost:22350`
were CC mux endpoints that routed collector metrics to MetricConsumer.
In Kubernetes this is replaced by setting the `CONTROLPLANE_CONSUMER_URL`
environment variable on all collector pods pointing directly at MetricConsumer:
```
CONTROLPLANE_CONSUMER_URL=http://metricconsumer.zenoss.svc.cluster.local:8443/api/metrics/store
```

---

## Collector Design Principles

### The collector is a first-class deployment unit
A collector is an independent, self-contained deployment that can run either
co-located with the platform or remotely in a separate cluster.

### Two deployment modes, one set of manifests
The manifests in `core/collector/` are identical regardless of deployment mode.
Only the ConfigMap values differ:

**Co-located (localhost collector):**
- Runs in the same namespace as the platform
- References platform services via ClusterDNS
- Named `localhost` to match Zenoss's default collector name

**Remote (named collector):**
- Runs in a separate cluster or namespace
- References platform services via external DNS or LoadBalancer IPs
- Named to match the collector registered in Zenoss (e.g. `datacenter-a`)

### The collector is self-contained
Each collector deployment includes:
- `collectorredis` — its own Redis instance for metric buffering
- `MetricShipper` — ships from collectorredis to platform MetricConsumer
- All collector daemons

The collector only needs three external connections to the platform:
- `zenhub` — device configs, event submission, model DataMaps
- `rabbitmq` — event publishing
- `MetricConsumer` — metric shipping via CONTROLPLANE_CONSUMER_URL

### collectorredis is not optional
CollectorRedis provides durable metric buffering at the collector level.
If connectivity to MetricConsumer is lost, metrics queue in collectorredis
until restored. Each collector has its own collectorredis instance.
This is not a CC artifact — it is a genuine architectural requirement.

---

## Image Selection Principles

### Use zenoss-local/zenoss-core:6.8.0 for all Zenoss services
All Zenoss application services (zope, zenhub, zenhubworker, zeneventd,
zenactiond, zenjobs, all collectors, MetricShipper) use this image.
ZEP (zeneventserver) is embedded in this image at `/opt/zeneventserver/`.

All zenoss-local images require `imagePullPolicy: Never` — they are not
in any registry, they are loaded directly into k3s containerd.

### Use official Docker Hub images for pure infrastructure
MariaDB, RabbitMQ, Redis, Memcached, Solr, ZooKeeper, VictoriaMetrics —
these have no Zenoss-specific code and use their official upstream images.

### Document every image decision
When an image choice is non-obvious, document:
- Which service and why
- What alternatives were considered
- What the specific requirement is

---

## Configuration Principles

### ConfigMap for non-sensitive configuration
All service endpoints, hostnames, and ports live in the `zenoss-config`
ConfigMap. Environment variables from the ConfigMap drive
`configure-zenoss.sh` which renders `global.conf` via `envsubst`.

### Secrets for credentials
All passwords and credentials live in `zenoss-secrets`.
Secrets are never committed to git (`secrets.yaml` is gitignored).
On cluster rebuild, apply `secrets.yaml` manually before any other resource.

### Environment variables drive configuration
The `configure-zenoss.sh` script runs at startup and renders `global.conf`
from `global.conf.tpl` using `envsubst`. Pod specs set env vars from the
ConfigMap and Secret. The rendered `global.conf` is what daemons read.

### Changes take effect via rolling restart
After editing a ConfigMap:
```bash
kubectl apply -f configmap.yaml
kubectl rollout restart deployment/<name> -n zenoss
```

---

## Startup Ordering Principles

### initContainers implement all prerequisites
Every ControlCenter Prereq becomes a Kubernetes initContainer.
The main container does not start until all initContainers succeed.

### Dependency chain must be explicit
Each service's initContainers check actual service health, not just
DNS resolution. A service being DNS-resolvable does not mean it is ready.

Standard health check patterns:
- MariaDB: `mysqladmin ping -h host`
- Redis: `redis-cli -h host ping`
- ZooKeeper: `echo ruok | nc host 2181`
- RabbitMQ: `nc -z host 5672` (use busybox — NOT rabbitmq-diagnostics)
- Solr: `curl -sf http://host:8983/solr/admin/info/system`
- ZenHub: `nc -z host 8789`
- ZEP: `curl -sf http://host:8084/zeneventserver/api/1.0/heartbeats`

### Never use rabbitmq-diagnostics for remote health checks
`rabbitmq-diagnostics` uses Erlang node resolution, not DNS, and does not
accept `--hostname` flags. Use `busybox:1.36` with `nc -z host 5672` for
all RabbitMQ readiness checks in initContainers.

### ZenHub is the critical dependency for collectors
No collector can do useful work without zenhub. ZenHub must be healthy
before any collector initContainer completes. Collectors should wait for
zenhub, not just rabbitmq and redis.

---

## Observability Principles

### Daemon logs go to files, not stdout
Zenoss daemons log to `/opt/zenoss/log/<daemon>.log`, not stdout.
`kubectl logs` shows supervisord output only. Access daemon logs via:
```bash
kubectl exec -n zenoss <pod> -- tail -f /opt/zenoss/log/<daemon>.log
```

### Readiness probes gate traffic
No service receives traffic until its readiness probe passes.

### Liveness probes restart truly broken services
Liveness probe timing is more generous than readiness.
`initialDelaySeconds` for liveness is always >= `initialDelaySeconds` for
readiness.

---

## Known Gotchas (Do Not Repeat)

- `runAsUser: 1337, runAsGroup: 1206` — NOT 1337 for group (zenoss gid=1206)
- `enableServiceLinks: false` on all zenoss-core pods — prevents K8s injecting
  `<SVC>_PORT` env vars that break apps expecting plain integer port numbers
- `imagePullPolicy: Never` on all zenoss-local images
- Fix-permissions initContainer (runAsUser: 0) needed for non-root services
  with PVCs — PVCs provision as root-owned
- `MARIADB_*` env vars with mariadb:10.6, not `MYSQL_*`
- Check actual binary paths inside images before writing commands —
  don't assume paths from documentation

---

## ControlCenter to Kubernetes Translation Reference

| ControlCenter Concept | Kubernetes Equivalent |
|---|---|
| Services[] hierarchy | Deployments/StatefulSets in namespace |
| ImageID | spec.containers[].image |
| Command | spec.containers[].command |
| RunAs | spec.securityContext.runAsUser |
| Endpoints (export) | Service (ClusterIP) |
| Endpoints (import) | ClusterDNS reference |
| Volumes (persistent) | volumeClaimTemplates |
| Volumes (tmp) | emptyDir |
| ConfigFiles | ConfigMap subPath mount or envsubst rendered |
| Context variables (127.0.0.1) | ConfigMap ClusterDNS names |
| Prereqs | initContainers |
| HealthChecks | readinessProbe + livenessProbe |
| RAMCommitment | resources.requests.memory |
| CPUCommitment | resources.requests.cpu |
| Instances.Min/Max | replicas + HPA |
| StartLevel | initContainer ordering |
| Launch: manual | replicas: 0 |
| controlplane_consumer (:8444/:22350) | CONTROLPLANE_CONSUMER_URL env var |
| mux (port 22250) | Direct ClusterDNS service references |
| collectorredis (per-delegate) | collectorredis StatefulSet in collector tier |
