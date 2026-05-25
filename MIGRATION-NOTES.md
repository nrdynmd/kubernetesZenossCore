# Migration Notes: 6.3.2 → 6.8.0

**Date:** 2026-05-25
**Branch:** zenoss-6.8.0

This document captures what changed between the 6.3.2 Control Center deployment
and the 6.8.0 Kubernetes deployment, and what future version migrations should
know before starting.

---

## Image Changes

| Aspect | 6.3.2 | 6.8.0 |
|--------|-------|-------|
| Platform image | `zenoss/core_6.3:6.3.2_1` | `zenoss-local/zenoss-core:6.8.0` |
| Image source | Official Docker Hub (pre-built) | Self-built via xeenose repo |
| Python runtime | Python 2.7 | Python 2.7 (unchanged) |
| ZEP | Separate service image | Embedded in zenoss-core at `/opt/zeneventserver/` |
| MetricConsumer | Bundled in CC | Not built — absent in this assembly |
| CentralQuery | Bundled in CC | Not built — absent in this assembly |
| MetricShipper | Bundled in CC | Not built — absent in this assembly |
| Image pull | `Always` from registry | `Never` — pre-imported into k3s via `docker save \| k3s ctr images import` |

The 6.8.0 image is assembled by the [xeenose](https://github.com/zensaiello/xeenose)
project from open-source prodbin, ZenPacks, and a Maven-built ZEP 2.6.1. It is not
a pull from any registry.

---

## Architecture Differences

### ZODB backend
- **6.3.2**: ZEO server (`zodb` StatefulSet, port 8100). Zope/zenhub connect via
  ZEO protocol to a dedicated server process.
- **6.8.0**: RelStorage/MySQL. No ZEO server. All Zenoss daemons connect to
  MariaDB directly via `relstorage` using MySQL-dialect config in `zodb.conf`.

This is the single most impactful architectural change. Any manifest referencing
a `zodb` host/port is wrong for 6.8.0.

### Metrics pipeline
- **6.3.2**: MetricConsumer (collector UDP → OpenTSDB write), CentralQuery
  (OpenTSDB read), MetricShipper (collector-side forwarder), OpenTSDB/HBase.
- **6.8.0**: VictoriaMetrics replaces HBase+OpenTSDB. MetricConsumer,
  CentralQuery, MetricShipper are absent from this build. The TSDB is ready but
  the bridging services are not deployed.

### Image build system
- **6.3.2**: Pre-built monolithic image from Zenoss Docker Hub.
- **6.8.0**: Multi-stage Dockerfile assembles prodbin (Python wheel), ZenPacks
  (pip from GitHub tags), and ZEP (Maven build from source) into a runtime image
  layered on `zenoss-product-base`. Build requires resolving private Maven
  dependencies extracted from the 6.6.0 CC image.

### Orchestration
- **6.3.2**: Control Center (serviced) — proprietary orchestrator.
- **6.8.0**: Kubernetes (k3s) — standard primitives (Deployment, StatefulSet,
  Service, PVC, ConfigMap, Secret, PDB).

---

## Compatibility Fixes Required in the Image

These were not needed in 6.3.2 because the official image pre-integrated them.
All fixes are in the `zenoss-core/Dockerfile` in the xeenose repo.

### Python package conflicts

| Package | Problem | Fix |
|---------|---------|-----|
| `automat` | Uses `inspect.getfullargspec` (Python 3 only) — `ImportError: cannot import name getfullargspec` | Install Python 2-compatible version |
| `inotify_simple` | Required by `Products/Jobber/log.py:22` at ZCML load time — `ImportError: No module named inotify_simple` | `python2 -m pip install inotify_simple` |
| `transaction` | product-base installs 2.x; ZODB 4.x and Zenoss 6.8.0 require 1.x API | `python2 -m pip install "transaction<2.0"` |
| `Twisted` | Version incompatibility with Python 2.7 stack | Pin to `18.9.0` |
| `zope.interface` | Version incompatibility | Pin to `4.7.2` |

### Code patches

| Location | Problem | Fix |
|----------|---------|-----|
| `Products/Jobber/manager.py` | `transaction.manager.manager` removed in transaction 2.x | `sed` patch to `transaction.manager` |
| `Products/*/` (scan) | Celery 3.1.x removed `app.register_task()`; code used old API | `sed` patch to `app.tasks.register()` |

### Missing configuration files
- **`zodb.conf.tpl`**: Not present in 6.8.0 product-base. `ConfigurationError:
  zodb.conf: No such file or directory` at startup. Added to `zenoss-core/etc/`
  and rendered by `configure-zenoss.sh`.
- **`zope.conf.tpl`**: Must use explicit variable list in `envsubst` — ZConfig's
  own `$INSTANCE` reference is blanked if you do a blanket substitution. Fixed in
  configure-zenoss.sh.

### ZenPackLib
- `TypeError: readonly attribute` when `load_yaml()` tries to set class attributes
  on read-only Zope persistent object classes. Fixed in xeenose build.

---

## Manifest Changes Required

### Command syntax changes

| Service | 6.3.2 command | 6.8.0 command | Reason |
|---------|--------------|--------------|--------|
| zenhub | `zenhub run -c --logfileonly --monitor localhost` | `zenhub run -c --logfileonly` | Same pattern, works as-is |
| zenhubworker | `zenhubworker --workerlist adminsvc` | `zenhubworker run adm` | Worklist is positional arg (not a flag); name is `adm` not `adminsvc` |
| zenjobs | `zenjobs run --logfileonly` | `zenjobs worker --loglevel=info --logfile=zenjobs --broker=...` | Pure Celery in 6.8.0; `run` subcommand gone; `--logfile` is a config key selector |
| zeneventserver | N/A (separate image) | `start-zep.sh` | ZEP embedded; Jetty startup script |

### New configuration requirements

| Item | Required in 6.8.0 | Not needed in 6.3.2 |
|------|-------------------|---------------------|
| `hubpasswd` file | Must be created at startup: `echo "admin:${PASSWORD}" > /opt/zenoss/etc/hubpasswd` | File was pre-populated in CC image |
| `zenjobs_log_levels.conf` | Must be `touch`-created before starting worker | Pre-populated in CC image |
| `--broker` flag for zenjobs | Must pass explicit AMQP URL — `ZenCeleryConfig.broker_url` is ignored by Celery 3.x (lowercase vs BROKER_URL uppercase) | CC image pre-configured Celery correctly |
| `zodb.conf.tpl` | Required for RelStorage config | Not needed (6.3.2 used ZEO, different config) |

### Memory limits
- **zenjobs**: 512Mi is insufficient for the Celery worker loading the full Zenoss
  product stack under Python 2.7. Minimum: **1Gi**.
- **zope**: 2Gi limit is appropriate; first-run init (`zenbuild`, `zenmigrate`)
  peaks near 1.5Gi.

### Probe patterns
- `pgrep -f zenjobs.py` does not match the running process. The binary is installed
  as `/opt/zenoss/bin/zenjobs` (no `.py` suffix). Use `pgrep -f bin/zenjobs`.
- Same principle applies to any other daemon probe that references a `.py` file —
  verify actual process name inside the image before writing probes.

### zope first-run split
- In 6.3.2, a single startup command handled everything.
- In 6.8.0, ZODB bootstrap must run before zenhub (zenhub needs `root["Application"]`
  in ZODB to start). Solution: `zodb-bootstrap` initContainer runs
  `configure-zenoss.sh` (which includes `zenbuild` on first boot) BEFORE the
  `wait-for-zenhub` initContainer. The main zope container then waits for zenhub
  before starting `runzope`.

---

## Known Gaps in 6.8.0 vs 6.3.2

### MetricConsumer, CentralQuery, MetricShipper
The full metrics pipeline (collector → MetricShipper → MetricConsumer → TSDB →
CentralQuery → zope) is not functional because three bridging services are absent.

**Impact**: Zenoss UI will not display performance graphs. Thresholds based on
metrics will not fire. Collection daemons can run but data goes nowhere.

**Path to resolution**: These services need to be built from Control Center source
or extracted from a CC release image and containerized separately. VictoriaMetrics
is already deployed and ready to receive data on port 4242.

### Solr collections created dynamically
In 6.3.2 CC deployments, the `zenoss_model` and `zenoss_events` Solr collections
were often pre-created. In 6.8.0 on k8s:
- `zenoss_model` is created by ZenHub on first boot.
- `zenoss_events` is created by ZEP on first boot.

Wait-for-solr initContainers must check `/solr/admin/info/system` (Solr itself),
NOT `/solr/zenoss_model/admin/ping` (collection does not exist yet).

---

## Lessons Learned for Future Version Migrations

### Before writing any manifests
1. **Verify binary paths inside the image** — don't assume `/opt/zenoss/bin/NAME`
   exists. Shell scripts installed by pip go to `/usr/local/bin/` and may or may
   not be symlinked. Check with `find /opt/zenoss/bin /usr/local/bin -name "zen*"`.
2. **Verify daemon invocation** — the 6.3.x `zenfunctions`-style shell wrappers
   (`run`, `start`, `stop`, `logfileonly`) may not exist. Test with `--help` inside
   a running container before writing commands.
3. **Verify process names for probes** — `pgrep -f NAME.py` only works if the
   process actually has `.py` in its argv. Exec into a running container and run
   `ps aux | grep NAME` to confirm.
4. **Read the ZODB backend from the image** — check `global.conf.tpl` or the
   configure script to determine whether the image expects ZEO, RelStorage, or
   FileStorage. This drives the entire dependency chain.

### Image assembly
5. **Celery version / config key naming** — Celery 3.x uses `BROKER_URL` (uppercase);
   Celery 4.x uses `broker_url` (lowercase). If the Python config object uses 4.x
   naming but 3.x is installed, broker config is silently ignored.
6. **Python 2.7 package pinning** — many packages have dropped Python 2.7 support.
   Any pip install of an unpinned package risks pulling a 3.x-only version.
   Pin aggressively: `transaction<2.0`, `Twisted==18.9.0`, `zope.interface==4.7.2`.
7. **Missing conf files cause silent failures** — `zenjobs_log_levels.conf`,
   `zodb.conf`, `hubpasswd` all have the same pattern: the code does `open(path)`
   and raises `IOError` with no graceful fallback. The container crashes with no
   obvious error in kubectl logs (output goes to log file, not stdout). Always check
   `/opt/zenoss/log/*.log` inside the container, not just `kubectl logs`.

### Rolling update behavior
8. **`maxUnavailable: 0` keeps old RS alive during rollout** — while the new pod
   is not yet Ready, the old ReplicaSet pod continues running. During debugging,
   `kubectl delete pod -l app=NAME` is necessary to force immediate replacement;
   otherwise the old pod stays indefinitely waiting for the new one to pass probes.

### Authentication
9. **ZenHub uses a flat file, not ZODB, for worker auth** — `FilePasswordDB` reads
   `/opt/zenoss/etc/hubpasswd`. Fixing ZODB admin passwords has no effect on
   worker authentication. When workers get `UnauthorizedLogin`, check hubpasswd
   first.
10. **hubpasswd must be created by the startup command** — it is not persisted
    anywhere. Every container start must write it. A one-time `kubectl exec` fix
    is always ephemeral.
