# GPU Cluster Bootstrap (MicroK8s)

Lean automation for provisioning a GPU-capable MicroK8s host and onboarding users.

## Project structure

Root-level scripts are the documented entrypoints (Quick start and `make` targets).
They are thin wrappers that forward to the implementations in `scripts/`, which can
also be invoked directly — each resolves its own directory and sources `scripts/lib/`.

- `install.sh` – primary entrypoint; forwards to `scripts/install_cluster.sh`.
- `add-users.sh` – forwards to `scripts/add_users.sh`.
- `fix-admin.sh` – forwards to `scripts/fix_admin.sh`.
- `scripts/install_cluster.sh` – primary idempotent installer: refreshes host packages (apt + snap), then installs/configures MicroK8s + addons (loads the repo `.env`).
- `scripts/add_users.sh` – creates users, applies SSH keys, forces first-login password reset.
- `scripts/fix_admin.sh` – grants admin-group access and writes per-user kubeconfig.
- `scripts/lib/common.sh` – shared shell utilities (logging, validation, package install helper).
- `scripts/lib/env.sh` – shared `.env` loader (used by `scripts/install_cluster.sh`).
- `Makefile` – repeatable linting/formatting/check workflows + common operational commands.

## Quick start

```bash
cp .env.example .env
sudo ./install.sh
```

You can still pass MetalLB range inline:

```bash
sudo ./install.sh "192.168.1.200-192.168.1.220"
```

Optional environment variables (from `.env` or process env):

- `MAIL_EXPIRE` (default: `admin@example.com`) for cert-manager issuer email.
- `ENABLE_LETSENCRYPT` (default: `1`) to create a `letsencrypt-prod` ClusterIssuer (only `0/false/no/off` disable it).
  - The HTTP-01 solver auto-detects the ingress class (`public` → `nginx` → `traefik`; falls back to the cert-manager default). Override with `LETSENCRYPT_INGRESS_CLASS`.
- `METALLB_RANGE` to configure MetalLB.
- `ADDON_ENABLE_TIMEOUT_SECONDS` (default: `300`) timeout per addon enable step so one stuck addon does not block the rest.
- `GPU_TIME_SLICING_REPLICAS` (default: `25`) to set GPU operator time-slicing replicas for the `any` profile and bundled MIG profiles.
- `GPU_TIME_SLICING_DEFAULT_PROFILE` (default: `any`) to choose the default profile key in `time-slicing-config-fine` (recommended for mixed fleets, including DGX Spark).
- `GPU_OPERATOR_NAMESPACE` (default: `auto`) namespace where the GPU Operator runs; `auto` probes `gpu-operator-resources` (MicroK8s gpu addon) then `gpu-operator` (standard Helm install).

Command-line arguments take precedence over values from `.env`.

Create users (newline-separated):

```bash
sudo USER_PASSWORD='ChangeMeNow!' ./add-users.sh $'alice\nbob' 'ssh-ed25519 AAAA...'
```

Grant Kubernetes/admin access:

```bash
sudo KUBECONFIG=/home/admin/.kube/config ./fix-admin.sh $'alice\nbob'
```

Re-running the installer is idempotent and also upgrades the host — package refresh plus cluster reconciliation — so it doubles as the upgrade path:

```bash
sudo ./install.sh
```

## Repeatable maintenance

```bash
make lint          # shellcheck
make format        # shfmt
make check         # alias for lint (shellcheck)
```

## Makefile automation

```bash
make install METALLB_RANGE="192.168.1.200-192.168.1.220"
make add-users USERS=$'alice\nbob' USER_PASSWORD='ChangeMeNow!' USER_SSH_KEY='ssh-ed25519 AAAA...'
make fix-admin USERS=$'alice\nbob' KUBECONFIG=/home/admin/.kube/config
```
