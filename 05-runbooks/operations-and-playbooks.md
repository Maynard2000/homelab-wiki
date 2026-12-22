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

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook. To add a new subdomain or node, update `VHOSTS` in `scripts/render_network_truth.py` or `inventory.ini`, then run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

### Caddy & HTTPS Ownership

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml` on `pihole`. Preserve `# BEGIN/END ANSIBLE MANAGED KANBAN ROUTE` markers so `deploy-ee-kanban.yml` remains idempotent. Always trigger `docker restart caddy` after Caddyfile edits and verify `docker ps` shows `Up` plus `HTTP/2 200`.

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban system runs two planes on `infra-pi-01.home`:

| Plane | Port | Workspace | Ingress |
|---|---|---|---|
| Prod (`main`) | `:8088` | `/mnt/telemetry-data/kanban` | `kanban.home` |
| Dev (`develop`) | `:8089` | `/mnt/telemetry-data/kanban-dev` | `kanban-dev.home` |

Deploy commands from `~/homelab-iac`:

```bash
# Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod
# Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev
# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

The self-healing PR pipeline: escalated tasks trigger `worker.py` to snapshot project state, check out `fix/<rca-id>`, patch and run `pytest -v`, replay on Dev (`:8089`), then open a GitHub PR for human merge.

### Service Bringup SOP

1. **Select node** from inventory based on service requirements.
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy** via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`).
4. **Start & enable** using [systemd](/glossary#systemd) or [OpenRC](/glossary#openrc).
5. **Verify** health check, review logs, rollback if needed.
6. **Post-deploy**: commit to `homelab-iac`, update wiki, reindex Qdrant RAG.

### Scout & Surgeon Pipeline Stages

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract map |
| Scout | `z170n` (`192.168.1.103:8080`) | Identify target slices |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Generate edits |
| Verify | `ai-master` → `orin-nano` | Sandbox & diff |
| Approve | Web UI | Human gate |

## Deployment & Wiring

### Ports & Networking

- Caddy runs on `network_mode: host` (Pi-hole web UI on `:8080`/`:8443`, `dns.listeningMode = ALL`) so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.
- Ensure `pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.
- EE-Kanban OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are persisted in `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Diskless Alpine Gotchas

- OpenRC background processes fail with `exit status 255` if `HOME` is unset or `/.ssh/known_hosts` is unwritable. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`).
- Copy git-initialized directories via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` to avoid read-only `.git/objects` failures.
- Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings containing `{uri}` to avoid Jinja2 template syntax errors.

### OtterWiki Migration

```bash
docker-compose -f /opt/otterwiki/docker-compose.yml down
rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

Update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml` before applying.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:59 PM EST.*
