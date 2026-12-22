# Ansible Deployment & Operational Runbooks

## Purpose & Architecture

Ansible is the primary configuration management and deployment engine for the homelab cluster. Playbooks live in `~/homelab-iac/playbooks/` and target nodes defined in `~/homelab-iac/inventory.ini`. The architecture follows a hub-and-spoke model: `ai-master` (`192.168.1.102`) acts as the Ansible control node, pushing configurations over SSH to edge nodes running diverse operating systems — from ARM64 Raspberry Pis to Alpine Linux appliances.

The system enforces a **Flux-Resilient Hardware Standard**: mutable hardware state (RAM size, DIMM counts, GPU models, `/dev/sd*` paths, NIC names like `enp9s0`) is never hardcoded in `profile_infra.yaml`, playbooks, or systemd units. The `profile_infra.yaml` file remains declarative for roles and intended services only.

Key playbooks in active use:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Provision AGX Orin node |
| `pihole.yml` | Deploy Pi-hole DNS |
| `sync-network-truth.yml` | Reconcile network state |
| `otterwiki.yml` | Deploy OtterWiki service |
| `deploy-ee-kanban.yml` | Deploy EE-Kanban (prod/dev) |
| `deploy-cloudflare-https.yml` | Own Caddyfile & Docker Compose |

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py`) extends Ansible operations with a 3-tier AST code-editing workflow across the cluster. It maps AST/Web contracts on `orin-nano`, scouts target slices on `z170n`, drafts verified edits on `agx-orin`, and stages a unified diff for human approval before modifying any file on disk.

## Configuration & Components

### Inventory & Connection Rules

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. `ansible_connection` must always be set to `ssh`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### DNS & Ingress Ownership

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts` on `pihole`. Never add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook. To add a new subdomain or node, update `VHOSTS` in `scripts/render_network_truth.py` or `inventory.ini` and run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

### Caddy & Reverse Proxy

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml` on `pihole`. Caddy runs with `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. Pi-hole web UI listens on `:8080`/`:8443` with `dns.listeningMode = ALL`.

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban system runs two planes on `infra-pi-01.home`:

| Plane | Port | Workspace | Ingress |
|---|---|---|---|
| Prod (`main`) | `:8088` | `/mnt/telemetry-data/kanban` | `kanban.home` |
| Dev (`develop`) | `:8089` | `/mnt/telemetry-data/kanban-dev` | `kanban-dev.home` |

Deployment commands from `~/homelab-iac`:

```bash
# Deploy Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod

# Deploy Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev

# Deploy specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

The self-healing PR pipeline: tasks hitting `3/3 ESCALATED` trigger `worker.py` to snapshot project state, check out `fix/<rca-id>`, patch the modular file, run `pytest -v`, replay on Dev (`:8089`), and open a GitHub PR for human merge.

### Scout & Surgeon Pipeline Stages

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract map |
| Scout | `z170n` (`192.168.1.103:8080`) | Target slices |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Edit hunks |
| Verify | `ai-master` → `orin-nano` | Syntax check |
| Approve | Web UI | Human gate |

## Deployment & Wiring

### Service Bringup SOP

1. **Select node** from inventory based on service requirements (CPU, RAM, [GPU](/glossary#gpu)).
2. **Prepare directory** on the target node (e.g., `/opt/<service>`).
3. **Deploy** via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`).
4. **Start & enable** using the appropriate init system (systemd or [OpenRC](/glossary#openrc)).
5. **Verify** service status, logs, and health check.
6. **Post-deploy**: commit to `homelab-iac`, update wiki, reindex Qdrant RAG.

### OtterWiki Migration Procedure

```bash
# 1. Stop container on source
docker-compose -f /opt/otterwiki/docker-compose.yml down

# 2. Sync data preserving UIDs
rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ \
  user@target-node:/opt/otterwiki/app-data/

# 3. Update hosts in otterwiki.yml & pihole.yml, then verify
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

### Diskless Alpine Gotchas

For nodes like `infra-pi-01.home` running diskless Alpine with OpenRC:

- **`HOME` unset in daemon context**: Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no` explicitly.
- **`scp -r` fails on `.git/objects`**: Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Pass a Python snippet via stdin that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Use `ansible -m script` or `blockinfile` instead of inline shell strings containing `{uri}`.

### Tailscale Invariants

Ensure `pihole` advertises `192.168.1.0/24` (`tailscale set --advertise-routes=192.168.1.0/24`) and Windows has no stale persistent routes (`route print 192.168.1.*`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
|

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:54 PM EST.*
