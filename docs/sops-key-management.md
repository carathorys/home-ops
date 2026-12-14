# SOPS key management

How the SOPS age key is used here, when it needs rotating, and how to do it.

> The commands below were checked against `sops` 3.13, `age-keygen` 1.4 and `talosctl` help
> output, but have not been run end to end yet. Read each step before running it.

## Current setup

- One age recipient (post-quantum `age1pq1…`) encrypts every `*.sops.yaml` file in `bootstrap/`,
  `kubernetes/` and `talos/` (see `.sops.yaml`).
- The private key lives in `./age.key` (gitignored; `.mise/config.toml` points `SOPS_AGE_KEY_FILE`
  at it) and in the cluster as Secret `flux-system/sops-age` (entry `age.agekey`), which
  kustomize-controller uses via `--sops-age-secret`.
- `bootstrap/sops-age.sops.yaml` is that same private key, encrypted to itself. It is only useful
  for bootstrapping a new cluster; it is **not a backup**: without the key you cannot open it.
- The repository is public. Every encrypted revision of every file is permanently downloadable.

List the encrypted files and how many recipients each has:

```sh
git ls-files -z | xargs -0 grep -l '^sops:' | while read -r f; do
  printf '%s recipients  %s\n' "$(yq '.sops.age | length' "$f")" "$f"
done
```

## When to rotate

There is no need for time-based rotation: age keys don't expire or weaken, and because old
ciphertext stays in public git history, a new key only protects future commits.

Rotate when the key may have leaked:

- a machine that held `age.key` was lost or compromised, or the key was copied somewhere unsafe;
- someone had cluster-admin (they can read `flux-system/sops-age`) or Talos access and should not
  any more.

After a leak, rotating the age key is **not enough**: the old ciphertext in git history can still
be decrypted with the old key, so the secrets inside must be replaced too (see
[After a leak](#after-a-leak-replace-the-secrets)).

## Recovering the key on a workstation

Anyone with the admin kubeconfig can restore `age.key` from the cluster:

```sh
kubectl -n flux-system get secret sops-age -o jsonpath='{.data.age\.agekey}' | base64 -d > age.key
chmod 600 age.key
```

When done editing secrets, delete `age.key` again rather than leaving it in the repo directory.

## Add an offline backup recipient

With a single recipient, losing the key (and the cluster) means regenerating every secret. Add a
second key that is kept offline (password manager, printed) and never stored in the cluster.

1. Generate it outside the repo. `age-keygen` makes a post-quantum key by default; keep it that
   way, since a classical (X25519 or YubiKey) recipient would be the weakest link:

    ```sh
    age-keygen -o ~/sops-backup.key   # prints the public key (age1pq1…)
    ```

2. In `.sops.yaml`, append `,<backup public key>` to the `age:` value of **both** `creation_rules`.

3. Re-wrap every file's data key for the new recipient set (needs the current key in `age.key`):

    ```sh
    git ls-files -z | xargs -0 grep -l '^sops:' | while read -r f; do sops updatekeys -y "$f"; done
    ```

4. Check that every file now lists 2 recipients (command in [Current setup](#current-setup)), and
   that the backup key alone can decrypt (`~/.config/sops/age/keys.txt` must not exist, or SOPS
   may use it instead):

    ```sh
    SOPS_AGE_KEY_FILE=~/sops-backup.key sops decrypt talos/secrets.sops.yaml > /dev/null && echo ok
    ```

5. Store `~/sops-backup.key` offline, then `shred -u ~/sops-backup.key`. Do **not** put it into
   `bootstrap/sops-age.sops.yaml` or the cluster.
6. Commit `.sops.yaml` and the re-encrypted files.

## Rotate the age key

The order matters: Flux does not reconcile `flux-system/sops-age` (only bootstrap applies it), so
the files must be readable by both keys while the cluster switches over. This avoids relying on the
Secret holding more than one identity.

1. **Generate the new key** and keep the old one in `age.key` for now:

    ```sh
    age-keygen -o new-age.key
    ```

2. **Encrypt to old + new.** Add the new public key to both `creation_rules` in `.sops.yaml`, then
   re-wrap and generate fresh data keys:

    ```sh
    git ls-files -z | xargs -0 grep -l '^sops:' | while read -r f; do
      sops updatekeys -y "$f" && sops rotate -i "$f"
    done
    ```

    Commit and push. Flux still decrypts with the old key.

3. **Switch the cluster to the new key.** Put the contents of `new-age.key` into
   `bootstrap/sops-age.sops.yaml` (`sops edit bootstrap/sops-age.sops.yaml`, replace the
   `age.agekey` value), then apply it and restart kustomize-controller so it picks it up:

    ```sh
    sops decrypt bootstrap/sops-age.sops.yaml | kubectl -n flux-system apply --server-side -f -
    kubectl -n flux-system rollout restart deployment/kustomize-controller
    flux reconcile kustomization cluster-apps --with-source
    flux get kustomizations -A   # all Ready, no "decryption" errors
    ```

4. **Drop the old key.** Make `new-age.key` the working key (`mv new-age.key age.key`), remove the
   old public key from both `creation_rules`, then:

    ```sh
    git ls-files -z | xargs -0 grep -l '^sops:' | while read -r f; do
      sops updatekeys -y "$f" && sops rotate -i "$f"
    done
    ```

    `sops rotate` matters here: `updatekeys` only re-wraps the existing data key, which the old key
    can still unwrap from earlier commits.

    Check that every file lists only the new recipient (plus the backup, if any), commit and push,
    and confirm `flux get kustomizations -A` is still Ready.

5. If there is a backup recipient and the leak may have included it, replace it the same way.
6. Destroy every copy of the old key.

## After a leak: replace the secrets

Do this **after** step 4 above, so that the new values are never encrypted to the old key.

| File                                                                                                                            | Contents                                   | What to do                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| `talos/secrets.sops.yaml`                                                                                                       | Talos/Kubernetes/etcd CAs, cluster secrets | Highest impact: allows minting admin talosconfigs and kubeconfigs. See [Talos PKI](#talos-pki).                               |
| `kubernetes/apps/secrets/external-secrets/secret-stores/secret.sops.yaml`                                                       | Bitwarden machine-account token            | Revoke and reissue in Bitwarden. Treat every secret that machine account can read as exposed and rotate the ones that matter. |
| `bootstrap/deploy-key.sops.yaml`                                                                                                | Flux GitHub deploy key                     | New SSH key pair; replace the deploy key in the GitHub repository settings.                                                   |
| `kubernetes/apps/network/cloudflare-dns/app/secret.sops.yaml`, `kubernetes/apps/cert-manager/cert-manager/app/secret.sops.yaml` | Cloudflare API tokens                      | Roll both tokens in the Cloudflare dashboard.                                                                                 |
| `kubernetes/apps/network/cloudflare-tunnel/app/secret.sops.yaml`                                                                | Cloudflare tunnel token                    | Refresh the tunnel token in Cloudflare Zero Trust.                                                                            |
| `kubernetes/apps/flux-system/flux-instance/app/secret.sops.yaml`                                                                | Flux webhook token                         | New random token; update the GitHub webhook secret.                                                                           |
| `kubernetes/apps/secrets/vaultwarden/app/secret.sops.yaml`                                                                      | Vaultwarden `ADMIN_TOKEN`                  | Generate a new admin token.                                                                                                   |
| `kubernetes/apps/media/qui/secret/qui-secret.sops.yaml`                                                                         | qui OIDC client secret                     | Regenerate the client secret in the Authentik provider.                                                                       |
| `cluster-secrets`, `lan-devices-secrets`, otbr, zigbee2mqtt                                                                     | Domain, LAN addresses, device paths        | Exposed but not secrets that can be rotated; nothing to do.                                                                   |

### Talos PKI

Anyone with `talos/secrets.sops.yaml` can issue themselves admin credentials, so every kubeconfig
and talosconfig derived from it is compromised too. `talosctl rotate-ca` rotates the Talos API CA
and the Kubernetes API CA on a running cluster, but not the etcd CA, the service-account key, the
secretbox encryption key or the cluster/bootstrap tokens, and topf would also need its bundle
updated to match. Treat this as rebuild-grade: plan it as a full cluster rebuild (`just talos
reset`, then a fresh secrets bundle — `topf secrets` leaves an existing `talos/secrets.sops.yaml`
untouched, so move it aside first — and `just bootstrap talos` / `just bootstrap apps`) rather than
an in-place fix.
