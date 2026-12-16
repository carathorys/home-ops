# AGENTS.md

Guidance for AI agents working in this repository: a GitOps-managed home Kubernetes cluster (Talos Linux, Flux).

## Ground rules

- **Do not commit or push unless the user explicitly asks.** Prepare changes, show them, wait for review. "Commit & push" applies to the changes discussed at that moment, nothing more.
- Commit messages: plain conventional commits (`feat(app): …`, `fix(…)`, `chore(…)`, `ci(…)`), no AI co-author trailers. Work goes straight to `main` (no PRs for own changes). Pull with `--rebase` before pushing; Renovate merges land on `main` often.
- **The live cluster is read-only for agents.** Use `kubectl get/describe/logs`, `flux get`, Prometheus/Loki queries. Do not `kubectl exec` into pods, apply, patch, delete, scale or reconcile unless the user asks for that specific action. All lasting changes go through Git.
- **Never put internal IP addresses, domains or credentials in plain text.** LAN addresses and other private values go into SOPS-encrypted Secrets and are referenced as `${VARIABLE}` via Flux substitution. Scan staged changes for private IPs before every commit.
- Don't print, test or exfiltrate secrets (admin credentials, API keys, tokens) unless asked.
- Edit repository files directly; keep code comments short and only where they explain something non-obvious.

## Tooling

All CLI tools are pinned in `.mise/config.toml` (lockfile `.mise/mise.lock`) and installed with `mise install`. mise also sets the environment:

| Variable            | Points to                           |
| ------------------- | ----------------------------------- |
| `KUBECONFIG`        | `./kubeconfig` (git-ignored)        |
| `TALOSCONFIG`       | `./talos/talosconfig` (git-ignored) |
| `SOPS_AGE_KEY_FILE` | `./age.key` (git-ignored)           |
| `SOPS_CONFIG`       | `./.sops.yaml`                      |
| `FLATE_SUPPLY`      | `./.flate/supply.yaml`              |

Outside a mise-activated shell, run commands via `mise exec -- <cmd>` or export `KUBECONFIG=$PWD/kubeconfig` yourself.

Task runner: `just` (`justfile`, plus `bootstrap/mod.just`, `kubernetes/mod.just`, `talos/mod.just`):

- `just kube reconcile` – make Flux pull the Git repository now.
- `just talos diff` / `just talos apply` / `just talos apply-node <node> [mode]` – Talos config via `topf` (shows a diff and asks first).
- `just talos upgrade[-node]`, `just talos upgrade-k8s` – Talos / Kubernetes upgrades.
- `just talos reset[-node]` – destructive, never run unasked.
- `just bootstrap talos|apps` – initial cluster bootstrap only.

Pre-commit hooks (`lefthook`, `.lefthook.toml`) format YAML/JSON/Markdown with `oxfmt`, format `just` and mise files, re-lock mise and lint workflows with `zizmor`. Expect files to be reformatted on commit.

The user's shell is zsh: in one-liners don't name a variable `path`, and `set -- $var` does not word-split (use `bash -c` for such loops).

## Repository layout

```
kubernetes/
  flux/cluster/ks.yaml        # root Kustomization "cluster-apps" -> ./kubernetes/apps, sets HelmRelease defaults
  components/common/          # per-namespace component: Namespace, shared OCIRepository, sops/cluster-secrets
  apps/<namespace>/
    kustomization.yaml        # namespace + components/common + list of app ks.yaml files
    <app>/ks.yaml             # Flux Kustomization(s) for the app
    <app>/app/                # HelmRelease, OCIRepository, secrets, volumes, routes, ...
talos/                        # Talos machine config patches for topf
  topf.yaml                   # nodes, versions
  all/ control-plane/ node/<name>/   # patches for all nodes / control plane / one node
bootstrap/                    # helmfile + secrets for the initial bootstrap
.github/workflows/            # Flate (PR render test), label sync
.flate/supply.yaml            # fake Secret values for offline Flate renders
docs/                         # extra docs (e.g. SOPS key management)
```

Namespaces: `auth`, `cert-manager`, `dbms`, `default`, `flux-system`, `home-assistant`, `immich`, `kube-system`, `media`, `network`, `observability`, `secrets`, `system`, `tools`.

## Adding or changing an app

Follow an existing app (e.g. `kubernetes/apps/tools/cyberchef`):

1. `<app>/ks.yaml`: Flux Kustomization with `targetNamespace`, `path: ./kubernetes/apps/<ns>/<app>/app`, `postBuild.substitute.APP` and `substituteFrom: cluster-secrets` (plus other Secrets as needed), `dependsOn` for prerequisites (e.g. `democratic-csi` for volumes, `postgres-cluster` for databases).
2. `<app>/app/`: usually a bjw-s `app-template` HelmRelease (chart via the shared OCIRepository from the common component), `kustomization.yaml`, and extra resources (PVC, ExternalSecret, NetworkPolicy, ...).
3. Add the `ks.yaml` to `kubernetes/apps/<ns>/kustomization.yaml`.
4. Pin images by tag **and** digest (`image:tag@sha256:…`); Renovate keeps them updated.
5. Validate locally: `kubectl kustomize <dir>` and `flate test all -p ./kubernetes/flux/cluster`.

HelmRelease defaults (install/upgrade remediation, CRD handling) are injected by `kubernetes/flux/cluster/ks.yaml`; don't repeat them per app. Drift detection is not enabled: if someone deletes a Helm-managed object, `flux reconcile helmrelease <name> -n <ns> --force` recreates it.

### Substitution gotchas

- Flux replaces `${VAR}` in all manifests of a Kustomization. To keep a literal `$` (e.g. regex groups in OTTL), write `$${1}`.
- Kubernetes collapses `$$` to `$` and expands `$(VAR)` in container `env` values and `command`/`args`; use another dollar-quote tag (e.g. `$fix$`) in SQL.
- YAML anchors don't cross `---` documents.

## Secrets

- **SOPS** (age): files named `*.sops.yaml` under `kubernetes/`, `talos/`, `bootstrap/`; only `data`/`stringData` are encrypted. Edit with `sops <file>` or `sops set`; encrypt new files with `sops -e -i <file>`. Flux decrypts them (decryption is set on every Kustomization).
- `cluster-secrets` (from `components/common/sops`) provides `SECRET_DOMAIN` to every namespace.
- **External Secrets** with the `bitwarden-secret-manager` ClusterSecretStore (Bitwarden Secrets Manager) for app credentials. Some ExternalSecrets build Secrets that are then used in `substituteFrom` (e.g. `postgres-secrets`, `media-cluster-secrets`, `lan-devices-secrets`).
- New `substituteFrom` Secrets or variables need a fake entry in `.flate/supply.yaml`, otherwise Flate warns.

## Networking

- Cilium CNI with L2-announced LoadBalancer IPs.
- Envoy Gateway with two Gateways: `envoy-internal` (LAN) and `envoy-external` (exposed via the Cloudflare tunnel). Apps attach `HTTPRoute`s. TLS 1.3 only (`ClientTrafficPolicy`); wildcard Let's Encrypt certificate (RSA 4096) from cert-manager.
- `kubernetes/apps/network/lan-devices`: Envoy `Backend` resources + `HTTPRoute`s that put LAN devices (KVMs, Proxmox, AdGuard, OTGW, SLZB) behind trusted HTTPS. Their addresses come from the SOPS secret `lan-devices-secrets`.
- `k8s-gateway` serves internal DNS for the cluster domain; `external-dns` (cloudflare-dns) manages public records; `cloudflared` runs the tunnel.
- Some LAN devices refuse connections from the node subnet; that is a device-side allow-list issue.

## Storage

- **democratic-csi** (TrueNAS API + iSCSI), two instances:
    - `iscsi` – zvols on the HDD `data` pool (default for app volumes).
    - `iscsi-nvme` – zvols on the NAS `nvme` pool (databases, model caches: Postgres, Ollama).
- Static NFS PVs with named storage classes (`movies`, `tv`, `downloads`, `home-assistant`, ...) for media and app configs, defined in each namespace's `persistent-volume-claims`.
- TrueNAS replicates the `nvme` pool to `data/backups/nvme` daily (snapshot + replication task on the NAS, outside this repo).
- Volume snapshots via the snapshot-controller (`system` namespace).

## Databases

`kubernetes/apps/dbms/postgres` – CloudNativePG cluster `postgres` (3 instances, vectorchord image for Immich, on `iscsi-nvme`, volume-snapshot backups pruned by a CronJob). Read/write service: `postgres-rw.dbms.svc.cluster.local:5432`.

To add a database for an app:

1. Bitwarden: add the password to the app's item.
2. `dbms/postgres/secrets/postgres-secrets.yaml`: map it into a variable (`dataFrom.extract` + `rewrite` prefix).
3. `dbms/postgres/cluster/secrets.yaml`: `kubernetes.io/basic-auth` Secret `<app>-user` with `username` and `password: ${VAR}`.
4. `dbms/postgres/cluster/cluster.yaml`: managed role with `passwordSecret: <app>-user`.
5. `dbms/postgres/cluster/databases.yaml`: a `Database` resource owned by that role.
6. The app gets its connection details from its own ExternalSecret.

CNPG cannot shrink volumes. Dragonfly (operator in `dbms`) provides Redis-compatible caches.

## Talos

- Talos Linux on three control-plane nodes (`avarath`, `hummianet`, `esutha`; `esutha` is a Proxmox VM). All nodes run workloads.
- Config is managed with `topf` (`talos/topf.yaml` + patches). Changes need `just talos apply-node <node>` (or `apply`) by the user. They are not applied by Flux.
- `talos/control-plane/00-cluster.yaml` holds API server settings (e.g. resource requests); `talos/node/hummianet/40-cpu-power.yaml` sets the CPU energy preference on that node.
- `generic-device-plugin` (kube-system) exposes `devic.es/dri` (GPU), `devic.es/kfd` (ROCm) and `devic.es/tun` (`/dev/net/tun`) to pods. Node Feature Discovery is disabled.

## Observability

- kube-prometheus-stack (Prometheus, Alertmanager), Loki, Tempo, Grafana (grafana-operator), OpenTelemetry Collector.
- Dashboards: `kubernetes/apps/observability/grafana/dashboards/` as JSON + `GrafanaDashboard` YAML. Main ones: `namespaces` (multi-select namespace overview) and `apps` (per-app or per-pod via a switch variable).
- The OpenTelemetry agent (`opentelemetry-collector/app/helmrelease-agent.yaml`) normalizes log severity per source and redacts Plex tokens. Fix mis-levelled logs there.
- `hostNetwork` pods report node-level network traffic, so per-pod network graphs for them show the whole node.

## Notable apps

- **Home Assistant** (`home-assistant` namespace): configuration lives on an NFS volume, edited through the `home-assistant-code-server` deployment (not in Git). The recorder uses the CNPG database `homeassistant` via `HASS_RECORDER_DB_URL` (`configuration.yaml`: `db_url: !env_var HASS_RECORDER_DB_URL`).
- **zigbee2mqtt**: uses a network coordinator (SLZB-MR5U, Ember adapter, serial port over TCP from a SOPS Secret). Never change the coordinator's IEEE address.
- **OTBR** (OpenThread border router, RCP over TCP on the SLZB) and **matter-server** run as separate `hostNetwork` deployments; Home Assistant reaches them through their Services.
- **Plex**: loudness analysis is disabled because of a Plex out-of-memory bug with some E-AC3 tracks; re-test after Plex fixes it.
- **CyberChef** (`tools`): served with a strict CSP and a Cilium policy that denies all egress.

## CI and dependency updates

- **Flate** (`.github/workflows/flate.yaml`) renders the whole Flux tree offline on every PR that touches `kubernetes/` and compares it with `main`, using `.flate/supply.yaml`. Run it locally with `flate test all -p ./kubernetes/flux/cluster` (add `--base origin/main` for the CI mode).
    - The action is held at v0.8.0: flate 0.8.1+ has a regression (upstream issue home-operations/flate#1774) where PRs touching apps that depend on `postgres-cluster` or the external-secrets stack fail with `OCIRepository dbms/cloudnative-pg` / `secrets/external-secrets` "no status reported". The `flate-pin-hold` rule in `.renovaterc.json5` keeps the pin, and the weekly `Flate unpin` workflow (`.github/workflows/flate-unpin.yaml`) opens a PR bumping the pin and removing the hold once #1774 is closed and a release notes mention it.
- **Renovate** (`.renovaterc.json5`) opens update PRs (weekend schedule) for images, charts, mise tools and actions.

## Debugging tips

- Flux state: `flux get ks -A`, `flux get hr -A`, `kubectl -n <ns> describe hr <name>`.
- Logs and metrics: Loki and Prometheus (via Grafana or their APIs); use the same time grid when correlating several queries.
- After node or storage issues, check democratic-csi, iSCSI sessions and CNPG cluster status first; many app restarts trace back to storage or to a busy `esutha` VM on Proxmox.
