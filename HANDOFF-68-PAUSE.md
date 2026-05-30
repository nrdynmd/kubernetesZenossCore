# Handoff — Zenoss 6.8.0 Kubernetes Effort (Paused)

## Status: Paused — Shifting to 6.3.2 with 6.8.0 Architecture

The 6.8.0 effort is being paused in favor of applying the architectural
improvements learned here to the 6.3.2 released images. See the reasoning
at the bottom of this document.

---

## Current State

### What Is Working
- All 16 pods (8 infrastructure + 8 platform) reach 1/1 Running
- ZEP (zeneventserver) processes events
- ZenHub is up with both worker pools registered (default + adm)
- Zope UI is accessible and login works (admin/zenoss)
- ZODB is initialized with dmd, organizers, and base catalog
- Solr zenoss_model collection is populated (43 objects indexed)
- All toolbox checks pass (findposkeyerror, zenrelationscan, zencatalogscan, zodbscan)
- Collector tier not yet written

### What Is Not Working / Not Done
- UI missing some graphics (CSS/image assets not fully rendering)
- Some underlying software version numbers not displaying correctly
- Metrics pipeline not implemented (CentralQuery, MetricConsumer, MetricShipper)
- Collector tier manifests not written
- Solr configset upload to ZooKeeper not automated (manual operator step)
- zenjobs Celery broker configuration fragile

---

## The Fundamental Challenge

Zenoss 6.8.0 was never released as a standalone installable. In the original
deployment it was always installed via:
1. The Bitrock installer (RPM/DEB) which placed files in specific locations
2. Control Center which handled initialization, config rendering, and service
   orchestration

The `zenoss/core_6.3` Docker image (the 6.3.2 release) was a complete, pre-built
artifact where all initialization had already been done. The 6.8.0 build via
xeenose produces raw wheel installs that require the equivalent of the Bitrock
installer's post-install steps to be reverse-engineered and replicated.

This means every initialization assumption baked into the original installer
becomes a bug we discover at runtime. The login form alone required five separate
fixes to get working.

---

## All Image Fixes Made (zenoss-core:6.8.0)

These are documented in `BUILDING-68-COMPLETE.md` and committed to the
`zenoss-6.8.0` branch of the xeenose repo. Summary:

| Fix | Root Cause |
|---|---|
| `/opt/zenoss/bin/` scripts missing | prodbin 6.8.0 scripts not pip entry points — copied from wheel-builder |
| `relstorage==1.6.2` | Not installed, required for RelStorage/MySQL ZODB backend |
| ZEP JAR dependencies | 7 runtime JARs missing from WAR, extracted from zenoss/core_6.3 |
| ZEP Java 21 module opens | `--add-opens` flags needed for Spring AOP under Java 9+ |
| ZEP working directory | `-DZENHOME` pointed at wrong directory |
| ZEP `zeneventserver.conf` envsubst | File not pre-processed, Spring read literal `${VAR}` strings |
| ZEP schema init | `zeneventserver-create-db --update_schema_only` needed at startup |
| `mysql` CLI missing | Required by `zeneventserver-create-db`, added `default-mysql-client` |
| `transaction.manager.manager` | Removed from transaction library, patched Jobber/manager.py |
| `zope.interface==4.7.2` pin | Twisted upgrade pulled in 5.x which broke ZenPackLib YAML load |
| `automat==0.8.0` pin | Python 2.7 compatible version needed for Twisted 18.9.0 |
| `Twisted==18.9.0` | 16.1.1 missing `prepareConnection` kwarg needed by zenhubclient.py |
| `yapps2==2.2.0` | Required by WhereClause.py for zenmigrate |
| `inotify_simple` | Required by Products/Jobber/log.py |
| `default-mysql-client` | Required by zeneventserver-create-db subprocess |
| `solr-servers` in global.conf.tpl | Missing key, model catalog defaulted to localhost:8983 |
| `/opt/zenoss/bin/python` symlink | zenfunctions hardcodes this path |
| `/opt/zenoss/Products` symlink | zenPath() hardcodes $ZENHOME/Products for module resolution |
| `zenoss-plugins.pth` | Adds DataCollector/plugins to sys.path for bare `import DataMaps` |
| `zenoss-toolbox` | Not installed, required for findposkeyerror etc. |
| ZenPacks as local wheels | GitHub unreachable in build env, extracted from working image |
| `gettext-base` | envsubst not installed in runtime image |

---

## configure-zenoss.sh First-Run Fixes

Five bugs in ZODB initialization that must be fixed permanently:

### Fix 1 — login_form.pt.metadata
`dirviewmonkey.py` locks out anonymous users from any `FSPageTemplate` without
a `.metadata` file. `login_form.pt` needs a metadata file granting anonymous
View access.

**Solution:** Add `login_form.pt.metadata` to the image at:
`/usr/local/lib/python2.7/dist-packages/Products/ZenModel/skins/zenmodel/`

### Fix 2 — zenmodel skin selection missing
`zenbuild` sets `portal_skins.default_skin = 'zenmodel'` but never creates
the zenmodel skin selection. `getSkinPath('zenmodel')` returns None so no
skin layers are active.

**Solution:** In first-run init after zenbuild:
```python
if 'zenmodel' not in ps.getSkinSelections():
    ps.addSkinSelection('zenmodel', 'custom,zenui,zentablemanager,zenevents,zenmodel')
    transaction.commit()
```

### Fix 3 — Admin user via ZODB PAS
`zpasswd.py` writes to `inituser` file in the initContainer. The main Zope
container runs in a separate writable layer — the file never crosses. Admin
user must be created directly in ZODB PAS.

**Solution:** In first-run init, use `doAddUser()` and `assignRoleToPrincipal()`
on both portal and root `acl_users`.

### Fix 4 — dmd._rq = True
`zenbuild` sets `dmd._rq = False`. `getExtraLoginFormContents()` detects this
and auto-submits a login form with hardcoded `admin:zenoss` credentials, causing
a redirect loop before the UI loads.

**Solution:** In first-run init after zenbuild:
```python
dmd._rq = True
transaction.commit()
```

### Fix 5 — login Python Script missing
The login form action posts to `/zport/login` which expects a Python Script
in `portal_skins/custom/login`. This script doesn't exist after `zenbuild`.

**Solution:** In first-run init, create a PythonScript in `portal_skins/custom`:
```python
request = context.REQUEST
response = request.RESPONSE
login = request.get('__ac_name', '')
password = request.get('__ac_password', '')
came_from = request.get('came_from', '') or context.absolute_url()
context.acl_users.updateCredentials(request, response, login, password)
response.redirect(came_from)
```

---

## Known Remaining Issues

### UI Missing Graphics
Some CSS assets and images are not rendering correctly. Root cause not
investigated — likely related to the `ZenUI3` duplicate product warning
or missing static assets from the JS build.

### Version Numbers Not Displaying
Some component version numbers show as unknown or empty in the UI.
Root cause not investigated.

### Metrics Pipeline Not Implemented
CentralQuery, MetricConsumer, MetricShipper are not in the service.json
and were not built. Public repos exist:
- CentralQuery: https://github.com/zenoss/query
- MetricConsumer: https://github.com/zenoss/zenoss-metric-consumer
- MetricShipper: https://github.com/zenoss/metricshipper

Fix mechanism: `CONTROLPLANE_CONSUMER_URL` env var for daemon metric posting,
`metric-url` in global.conf for UI graph queries. See KNOWN-GAPS.md.

### Solr Configset Not Automated
The `zenoss_model` Solr configset must be uploaded to ZooKeeper on first boot.
Currently a manual operator step. Should be automated in configure-zenoss.sh
or as an initContainer. Configset is stored in `zenoss-core/solr/zenoss_model/conf/`.

### Collector Tier Not Written
No manifests exist for the collector tier. Architecture is understood — see
ARCHITECTURE-PRINCIPLES.md and docs/ARCHITECTURE.md.

### First-Run Wizard Not Appearing
The Zenoss setup wizard that normally appears on first access to set the admin
password is not triggering. Root cause not investigated — likely related to
`dmd` initialization flags not being set correctly by `zenbuild`.

### devtypes Error on Login
A devtypes-related error appears after login. Likely requires a catalog rebuild
— similar issue was seen in the 6.3.2 K8s deployment. Root cause not
investigated.

### Duplicate Product Warnings
The `/opt/zenoss/Products` symlink causes Zope to scan the same Products
directory twice, producing duplicate product registration warnings. Cosmetic but
noisy. Long-term fix requires either `pip install --target=$ZENHOME` to place
Products directly under `$ZENHOME/Products/` (avoiding the symlink entirely), or
patching `zenPath()` to fall back to dist-packages when `$ZENHOME/Products` is a
symlink. Not worth fixing now — noted for future work.

---

## Why We Paused

Zenoss 6.3.2 (`zenoss/core_6.3:6.3.2_1`) is a complete, pre-built Docker image
where all initialization is already done. The K8s migration of 6.3.2 was already
mostly complete on the `main` branch of `zenoss-k8s`. 

The 6.8.0 effort revealed that building a working deployment from raw pip-installed
wheels requires replicating hundreds of undocumented installer steps. Each fix
reveals another assumption. The effort is valuable as a learning exercise but
not the right path to a working platform.

The architectural improvements from 6.8.0 (tier naming, collector independence,
pipeline understanding, configmap patterns) will be applied to the 6.3.2
deployment instead.

---

## To Resume This Effort

1. All image fixes are committed to `zenoss-6.8.0` branch of xeenose
2. Apply the five configure-zenoss.sh fixes listed above
3. Rebuild the image and test from a clean ZODB
4. Fix the UI graphics and version number issues
5. Build and integrate the metrics pipeline
6. Write the collector tier manifests
7. Automate the Solr configset upload

The five configure-zenoss.sh fixes are the highest priority — without them
every fresh ZODB deployment requires manual intervention.

---

## Repository State

- **xeenose** `zenoss-6.8.0` branch — image builds and all fixes
- **zenoss-k8s** `zenoss-6.8.0` branch — K8s manifests, PLATFORM-COMPLETE.md,
  MIGRATION-NOTES.md, OPERATIONS.md
