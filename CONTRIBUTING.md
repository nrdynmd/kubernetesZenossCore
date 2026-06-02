# Contributing

## Prerequisites for Local Deployment

- Kubernetes cluster (k3s recommended for single-node dev):
  `curl -sfL https://get.k3s.io | sh -`
- `kubectl` configured: `export KUBECONFIG=/etc/rancher/k3s/k3s.yaml`
- 12 GB RAM minimum, 16 GB recommended
- 100 GB disk minimum

## Quick Start (Development)

```bash
git clone <this-repo>
cd zenoss-k8s

kubectl apply -f namespace.yaml
cp secrets.yaml.example secrets.yaml
# Edit secrets.yaml with credentials (default "zenoss" is fine for dev)
kubectl apply -f secrets.yaml
kubectl apply -f configmap.yaml
kubectl apply -f core/infrastructure/
# Wait ~2 minutes for infrastructure
kubectl apply -f core/platform/
# Wait ~5 minutes for platform (first boot runs catalog reindex)
kubectl apply -f core/collector/configmap-collector.yaml
kubectl apply -f core/collector/
```

Access the UI at `http://<node-ip>:30980`. Default login: `admin` / `zenoss`.

## Adding a New Collector Daemon

Zenoss collector daemons follow the pattern in `core/collector/zenping.yaml`.
Key requirements for every new collector:

**1. Use the correct image:**
```yaml
image: zenoss/core_6.3:6.3.2_1
```

**2. Mount global.conf from `zenoss-collector-config`, not `zenoss-config`:**
```yaml
volumes:
  - name: global-conf
    configMap:
      name: zenoss-collector-config
      items:
        - key: global.conf
          path: global.conf
volumeMounts:
  - name: global-conf
    mountPath: /opt/zenoss/etc/global.conf
    subPath: global.conf
```
This routes collector metrics to `collectorredis` instead of central redis.
Omitting this causes metrics to bypass the collector MetricShipper pipeline.

**3. Pass the standard daemon flags:**
```bash
/opt/zenoss/bin/<daemon> run -c --logfileonly --monitor ${COLLECTOR_NAME}
```
`COLLECTOR_NAME` comes from the `zenoss-collector-config` ConfigMap.

**4. Set required environment variables:**
```yaml
env:
  - name: ZENHOME
    value: /opt/zenoss
  - name: ZENOSS_DAEMON
    value: "1"
  - name: CONTROLPLANE_CONSUMER_URL
    valueFrom:
      configMapKeyRef:
        name: zenoss-collector-config
        key: CONTROLPLANE_CONSUMER_URL
  - name: CONTROLPLANE
    valueFrom:
      configMapKeyRef:
        name: zenoss-collector-config
        key: CONTROLPLANE
  - name: COLLECTOR_NAME
    valueFrom:
      configMapKeyRef:
        name: zenoss-collector-config
        key: COLLECTOR_NAME
```

**5. Add an initContainer waiting for zenhub:**
```yaml
initContainers:
  - name: wait-for-zenhub
    image: busybox:1.36
    command:
      - sh
      - -c
      - |
        until nc -z zenhub.zenoss.svc.cluster.local 8789; do sleep 5; done
        echo "zenhub ready"
```

## Deploying a Remote Collector

For a collector running on a host outside the Kubernetes cluster:

1. Copy `configmap-collector-example.yaml`, rename it, and fill in all `<...>` placeholders
2. Apply it: `kubectl apply -f configmap-collector-<name>.yaml`
3. Deploy the collector manifests from `core/collector/` against the remote host,
   substituting the service addresses for the externally reachable addresses of
   `zenhub`, `metricconsumer`, `mariadb`, etc.

ZenHub must be exposed externally (NodePort or LoadBalancer) for remote collectors
to connect on port 8789.

## Label Standards

Every resource must carry:
```yaml
labels:
  app.kubernetes.io/name: <service-name>
  app.kubernetes.io/part-of: zenoss
  tier: <infrastructure|resmgr|collector|frontend>
```

Do not use bare `app: <name>` labels. The `app.kubernetes.io/name` label is
used for Service selectors, PDB selectors, and anti-affinity rules.

## Resource Standards

Every container must have:
- `resources.requests` and `resources.limits`
- `readinessProbe` and `livenessProbe`

Every Deployment and StatefulSet must have:
- A `PodDisruptionBudget`
- `podAntiAffinity` with `preferredDuringSchedulingIgnoredDuringExecution`
- `updateStrategy: type: RollingUpdate`

## initContainer Patterns

Follow the standard health-check patterns documented in `ARCHITECTURE-PRINCIPLES.md`
under Startup Ordering Principles. Always check actual service health, not just
DNS resolution.

## Reporting Issues

Please open an issue describing:
- The service that failed
- The error message from `kubectl logs` or `kubectl describe pod`
- The Kubernetes distribution and version
- Whether this is a fresh install or an existing deployment
