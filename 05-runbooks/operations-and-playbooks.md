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

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml` on `pihole`. Caddy runs with `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. Always trigger `docker restart caddy` after Caddyfile edits and verify `docker ps` shows `Up` (not `Restarting`).

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban deployment uses a dual-plane architecture:

| Plane | Host & Port | Branch |
|---|---|---|
| Prod | `infra-pi-01.home` (`:8088`) | `main` |
| Dev | `infra-pi-01.home` (`:8089`) | `develop` |

Deploy commands from `~/homelab-iac`:

```bash
# Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod
# Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev
# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

Persistence is handled via OpenRC scripts and `/etc/sudoers.d/ee-kanban-dev` committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Scout & Surgeon Pipeline Stages

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract map |
| Scout | `z170n` (`192.168.1.103:8080`) | Target slice ID |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Edit generation |

Verified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json` and require human approval via the web UI before applying.

## Deployment & Wiring

### Service Bringup SOP

1. **Select node** from inventory based on service requirements (CPU, RAM, [GPU](/glossary#gpu)).
2. **Verify port availability** and memory/VRAM budget on the target.
3. **Create service directory** on the node (e.g., `/opt/<service>`).
4. **Deploy via Ansible** playbook (`~/homelab-iac/playbooks/<service>.yml`).
5. **Start and enable** the service using the appropriate init system ([systemd](/glossary#systemd) or [OpenRC](/glossary#openrc)).
6. **Verify** via health check and log review.
7. **Commit** changes to `homelab-iac` and update the wiki.

### OtterWiki Migration

```bash
# Stop source container
docker-compose -f /opt/otterwiki/docker-compose.yml down
# Sync data preserving UIDs
rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/
# Dry-run playbook changes
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

Update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml` to the new target node.

### Common Gotchas

- **Diskless Alpine `HOME` unset**: OpenRC background processes fail with exit 255. Store deploy keys on persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` over read-only `.git/objects`**: Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Pass a Python snippet via stdin that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 conflicts. Use `ansible -m script` or `blockinfile` instead.

### Post-Deployment Hygiene

After any deployment: commit to `homelab-iac`, link the runbook in `home.md`, update the `services/` section, and run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | Open-source automation tool that pushes configuration to remote nodes over SSH using YAML playbooks. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **Caddy** | A web server acting as a reverse proxy, handling

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:39 PM EST.*
