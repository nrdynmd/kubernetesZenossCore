# Reference Manifests (6.3.2 era)

The directories below contain Kubernetes manifests from the 6.3.2 migration
effort. They are retained as reference material for writing the 6.8.0
manifests in `core/`.

Do not apply these manifests — they reference `zenoss/core_6.3:6.3.2_1`
and the old tier structure.

Delete this directory and these files once the `core/` manifests are
complete and validated.

- `01-infrastructure/` — infrastructure tier (MariaDB, Redis, RabbitMQ, Solr, etc.)
- `02-data/` — data tier (VictoriaMetrics, Grafana)
- `03-resmgr.yaml` — platform tier (zenhub, ZEP, zope, etc.)
- `04-collector/` — collector tier (placeholder)
- `05-frontend/` — frontend tier (zope)
