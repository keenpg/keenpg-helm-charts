# keenpg-operator Helm chart

Installs, in one release:

- the KeenPG operator (`KeenPGCluster`, `PGUpgrade`, `PGAdmin` CRDs);
- the KeenPG web console with its own PostgreSQL database;
- **monitoring**: Prometheus, Alertmanager and Grafana with the KeenPG dashboards;
- **logging**: Loki, and the "PostgreSQL Logs" dashboard in Grafana.

Each part can be turned off.

This chart is the Helm equivalent of the kustomize targets in `config/`:

| kustomize            | Helm                                              |
|----------------------|---------------------------------------------------|
| `config/default`     | `--set console.enabled=false --set monitoring.enabled=false --set logging.enabled=false` (operator + CRDs + RBAC only) |
| `config/keenpg`      | defaults (operator + console + console database)  |
| `config/singlenamespace` | `--set rbac.clusterWide=false`                |
| `config/monitoring`  | `monitoring.enabled=true` (default) |
| `config/logging`     | `logging.enabled=true` (default) |
| `config/console/remote-site-access.yaml` | `--set console.remoteSiteAccess.enabled=true` |

Contents:

1. [Install on one site (no multi-site)](#1-install-on-one-site-no-multi-site)
2. [Install with multi-site (DC, DR, NDC)](#2-install-with-multi-site-dc-dr-ndc)
3. [Upgrade an existing release](#3-upgrade-an-existing-release)
4. [Monitoring and logging](#4-monitoring-and-logging)
4. [CRDs](#crds)
5. [Main values](#main-values)
6. [Notes](#notes)

## 1. Install on one site (no multi-site)

One Kubernetes cluster, one console. Nothing else to do.

```bash
helm install keenpg ./charts -n keenpg-operator --create-namespace
```

Private `quay.io/keenpg` repositories:

```bash
helm install keenpg ./charts -n keenpg-operator --create-namespace \
  --set pullSecret.create=true \
  --set-file pullSecret.dockerconfigjson=$HOME/.config/containers/auth.json
```

Without monitoring and logging (for a small test machine):

```bash
helm install keenpg ./charts -n keenpg-operator --create-namespace \
  --set monitoring.enabled=false --set logging.enabled=false
```

Operator only, without the console, monitoring and logging:

```bash
helm install keenpg ./charts -n keenpg-operator --create-namespace \
  --set console.enabled=false --set monitoring.enabled=false --set logging.enabled=false
```

Console login (a random admin password is generated unless you set
`console.admin.password`):

```bash
kubectl -n keenpg-operator get secret keenpgo-console-admin \
  -o jsonpath='{.data.password}' | base64 -d; echo
kubectl -n keenpg-operator port-forward svc/keenpgo-console 8080:80
```

The **Multi-site** switch in the console's top bar stays off. Everything works
as before on this one site.

## 2. Install with multi-site (DC, DR, NDC)

Multi-site mode lets the console of one site manage the KeenPG clusters of the
other sites through their Kubernetes API servers: create, delete, SQL, Patroni,
backups, standby clusters, promote and planned switchover.

**Install the same way on every site** (DC, DR, NDC). Each site then has its own
operator, its own console, and a token the other sites' consoles use. Use the
console of any site to manage all of them. If the DC is lost, its console is
lost too, so the DR console is the one you use to promote.

### 2.1 On every site

```bash
helm install keenpg ./charts -n keenpg-operator --create-namespace \
  --set console.remoteSiteAccess.enabled=true
# add the pullSecret.* flags above if the repositories are private
```

`console.remoteSiteAccess.enabled=true` creates the Secret
`keenpgo-console-remote`: a token for the console's ServiceAccount, which
already has every permission multi-site mode needs (`pods/portforward`,
`pods/proxy`, `endpointslices`, ConfigMaps, `namespaces get` for the site's
identity).

### 2.2 Read the three values of each site

Run this on each site:

```bash
kubectl -n keenpg-operator get secret keenpgo-console-remote -o jsonpath='{.data.token}' | base64 -d; echo
kubectl -n keenpg-operator get secret keenpgo-console-remote -o jsonpath='{.data.ca\.crt}' | base64 -d
kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}'; echo
```

The server address must be one the other sites can reach (not `127.0.0.1`, and
not minikube's `192.168.49.2` from another machine), and it must be in the API
server's certificate. If it is not in the certificate, either add it
(`minikube start --apiserver-ips=<IP>`, or the `certSANs` of kubeadm), or tick
**No CA: skip the certificate check** in the console (only for tests).

### 2.3 Connect the sites in the console

In the console of each site:

1. Top bar: turn **Multi-site** on, name this site (for example `DC Delhi`, role DC).
2. Click the sites icon, then **Add site**, and paste the token, CA and server
   of every *other* site. Click **Test connection**: it lists what the token can and
   cannot do.
3. Pick a site in the top bar. Every page now works on that site.

Do this on the DR and NDC consoles too, so any console can take over.

### 2.4 Object storage for standby clusters

A standby on another site reads the primary's backups and WAL from object
storage (S3, MinIO, GCS or Azure). Every site must reach that storage. On the
primary: **Backup & Restore**, then **Add repository**. Then, on the primary's
page: **Create standby on another site**.

Safety rules the console enforces on every site:

- A standby cannot be promoted while any running primary, on any site the
  console can reach, writes to the repository it follows. Use **Planned
  switchover…** on the primary, which first makes the primary a standby and then
  promotes the standby, or shut the primary down first.
- If a site cannot be reached, promote needs the box "the primary site is really
  down" and a reason, which goes to the audit log.

### 2.5 Turning multi-site off again

Switch **Multi-site** off in the top bar. To revoke a site's token:

```bash
helm upgrade keenpg ./charts -n keenpg-operator --reset-then-reuse-values --set console.remoteSiteAccess.enabled=false
```

## 3. Upgrade an existing release

Use `--reset-then-reuse-values` (Helm 3.14 or newer): it keeps your own settings
and takes the new chart's defaults for everything new (such as `monitoring.*`).
Plain `--reuse-values` leaves the new parts out.

```bash
kubectl apply --server-side --force-conflicts -f charts/crds/
helm upgrade keenpg ./charts -n keenpg-operator --reset-then-reuse-values
# add a site to multi-site later:
helm upgrade keenpg ./charts -n keenpg-operator --reset-then-reuse-values --set console.remoteSiteAccess.enabled=true
kubectl -n keenpg-operator rollout restart deploy/keenpgo-console
```

A release older than multi-site or monitoring works with `--reuse-values`
too: the missing `console.remoteSiteAccess`, `monitoring` and `logging`
values count as off.

## 4. Monitoring and logging

On by default. What gets installed in the release namespace:

| Part | Objects | Data |
|---|---|---|
| Prometheus | `keenpg-prometheus` Deployment and Service, ClusterRole `keenpg-prometheus` | PVC `prometheusdata` (5Gi, 15 days) |
| Alertmanager | `keenpg-alertmanager` | PVC `alertmanagerdata` (5Gi) |
| Grafana | `keenpg-grafana`, Secret `grafana-admin`, the KeenPG dashboards | PVC `grafanadata` (5Gi) |
| Loki | `keenpg-loki`, dashboard "PostgreSQL Logs" | PVC `lokidata` (10Gi, 7 days) |

The console finds them by itself: Grafana opens under **Observability >
Dashboards**, Prometheus feeds **Insights**. The operator's OpenTelemetry
feature gates are on by default (`operator.featureGates`).

**Turn metrics and logs on for a cluster** in the console: **Create cluster >
Monitoring and logging**, or on an existing cluster **Overview > Features >
Monitoring and logging**. The console sets up the cluster's exporter and its
log shipping to Loki.

**Alerts.** Prometheus loads `files/monitoring/keenpg-alert-rules-pg.yml`
(plus `monitoring.prometheus.extraRules`). Alertmanager sends them with your
own `alertmanager.yml` (receivers for e-mail, Slack, PagerDuty...):

```bash
helm upgrade keenpg ./charts -n keenpg-operator --reset-then-reuse-values \
  --set-file monitoring.alertmanager.config=./alertmanager.yml
```

**Grafana's own login** (the console signs you in by itself; this is for
opening Grafana directly):

```bash
kubectl -n keenpg-operator get secret grafana-admin -o jsonpath='{.data.password}' | base64 -d; echo
kubectl -n keenpg-operator port-forward svc/keenpg-grafana 3000:3000   # http://localhost:3000/grafana/
```

**Sizes and how long data is kept:**

```bash
--set monitoring.prometheus.retention=30d --set monitoring.prometheus.storage.size=20Gi
--set logging.loki.retention=336h --set logging.loki.storage.size=50Gi
```

**OpenShift:** `--set monitoring.openshift=true --set logging.loki.runAsUser=null
--set logging.loki.runAsGroup=null --set logging.loki.fsGroup=null`.

**Your own Prometheus / Grafana instead:** `--set monitoring.enabled=false
--set console.prometheusURL=http://... --set console.grafanaURL=http://...`.
Your Prometheus needs the scrape jobs of `files/monitoring/prometheus.yml`.

**Uninstall keeps the data.** The four PVCs have `helm.sh/resource-policy:
keep`; delete them by hand to free the space.

### 4.1 Monitoring or logging already installed with kubectl

If you applied `config/monitoring` or `config/logging` before, let Helm take
those objects over (the data stays). Run on that site, with your release name
and namespace:

```bash
NS=keenpg-operator; REL=keenpg
for r in sa/prometheus sa/alertmanager sa/grafana sa/loki \
         cm/keenpg-prometheus cm/alert-rules-config cm/alertmanager-config cm/grafana-datasources \
         cm/grafana-dashboards-1 cm/grafana-dashboards-2 cm/grafana-dashboards-logging cm/keenpg-loki \
         secret/grafana-admin pvc/prometheusdata pvc/alertmanagerdata pvc/grafanadata pvc/lokidata \
         svc/keenpg-prometheus svc/keenpg-alertmanager svc/keenpg-grafana svc/keenpg-loki \
         deploy/keenpg-prometheus deploy/keenpg-alertmanager deploy/keenpg-grafana deploy/keenpg-loki; do
  kubectl -n $NS annotate $r meta.helm.sh/release-name=$REL meta.helm.sh/release-namespace=$NS --overwrite
  kubectl -n $NS label $r app.kubernetes.io/managed-by=Helm --overwrite
done
```

"NotFound" for a part you never installed is fine. Then upgrade, and remove
the old cluster-wide role (Helm makes its own, `keenpg-prometheus`):

```bash
helm upgrade keenpg ./charts -n keenpg-operator --reset-then-reuse-values
kubectl delete clusterrolebinding prometheus; kubectl delete clusterrole prometheus
```

The old Grafana password (`admin`) is kept: change it with
`--set monitoring.grafana.admin.password=...`.

## CRDs

The three CRDs are in `crds/`. Helm installs them on first install but never
updates or deletes them (the `KeenPGCluster` CRD alone is ~2.8 MB, too big to
live in the release Secret anyway). To upgrade them:

```bash
kubectl apply --server-side --force-conflicts -f crds/
```

## Main values

| Key | Default | Description |
|-----|---------|-------------|
| `operator.image.repository` / `.tag` | `quay.io/keenpg/keenpgo` / `v6.0` | Operator image |
| `operator.debug` | `false` | `KEENPG_DEBUG` (the kustomize manifest ships `true`) |
| `operator.featureGates` | `""` | `KEENPG_FEATURE_GATES` |
| `rbac.clusterWide` | `true` | `false` = Role/RoleBinding + `KEENPG_TARGET_NAMESPACE` |
| `rbac.name` | `keenpg-operator` | ClusterRole name (change for multiple installs) |
| `relatedImages.*` | see `values.yaml` | `RELATED_IMAGE_*` images for Postgres, pgBackRest, pgBouncer, exporter, upgrade, pgAdmin, collector |
| `pullSecret.*` | off | Create/use the registry pull Secret |
| `console.enabled` | `true` | Deploy console + console DB |
| `console.image.repository` / `.tag` | `quay.io/keenpg/keenpgo-ui` / `v6.0` | Console image |
| `console.prometheusURL` / `console.grafanaURL` | `""` | Prometheus / Grafana the console uses; empty = the ones of `monitoring.enabled` |
| `console.remoteSiteAccess.enabled` | `false` | Multi-site: make the token (`keenpgo-console-remote`) the consoles of other sites use to manage this site |
| `console.service.type` | `ClusterIP` | Use `NodePort` + `nodePort: 30080` for the upstream behaviour |
| `console.ingress.*` | off | Optional Ingress |
| `console.db.storage.size` | `10Gi` | Console DB volume |
| `monitoring.enabled` | `true` | Prometheus, Alertmanager, Grafana |
| `monitoring.prometheus.retention` / `.storage.size` | `15d` / `5Gi` | Metrics kept |
| `monitoring.prometheus.extraRules` | `""` | More alert rules (rules-file YAML) |
| `monitoring.alertmanager.enabled` / `.config` | `true` / example | Alertmanager and its `alertmanager.yml` |
| `monitoring.grafana.admin.*` | random password | Grafana's own login (`existingSecret` to bring yours) |
| `monitoring.grafana.service.type` | `ClusterIP` | `NodePort` to open Grafana directly |
| `monitoring.*.image.*` | Docker Hub images | Point them to your registry mirror |
| `monitoring.openshift` | `false` | `true` leaves out `fsGroup` |
| `logging.enabled` | `true` | Loki and the "PostgreSQL Logs" dashboard |
| `logging.loki.retention` / `.storage.size` | `168h` / `10Gi` | Logs kept |

## Notes

- The console DB password Secret (`keenpgo-console-db`) is generated once and
  kept on `helm uninstall` (`helm.sh/resource-policy: keep`), because the
  PVC also survives and the database keeps its first password. Delete both to
  start from scratch.
- Console, console DB and their Secret/ConfigMap/PVC names are fixed (the
  console finds them by name): one console per namespace.
- The console's own permissions are in `templates/console/rbac.yaml`; the
  operator's are in `templates/rbac.yaml`. Do not copy one over the other: the
  operator stops working (for example "leases is forbidden").
- Monitoring and logging object names are fixed (the console and Grafana
  find them by name): one monitoring stack per namespace. The Prometheus
  ClusterRole name is cluster-wide: change `monitoring.prometheus.clusterRoleName`
  for a second install in the same Kubernetes cluster.
- The monitoring images come from Docker Hub, which limits anonymous pulls.
  If pods show `ErrImagePull` / `toomanyrequests`, copy the images to your
  registry and set `monitoring.*.image.repository` and `logging.loki.image.repository`.
