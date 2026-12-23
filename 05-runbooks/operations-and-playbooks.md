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

`inventory.ini`, `scripts/render_network_truth.py`, and `playbooks/sync-network-truth.yml` are the **sole owners** of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook. To add a new subdomain or node, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

### Caddy & Reverse Proxy

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml` on `pihole`. Preserve `# BEGIN/END ANSIBLE MANAGED KANBAN ROUTE` markers so `deploy-ee-kanban.yml` remains idempotent. Always trigger `docker restart caddy` after Caddyfile edits and verify `docker ps` shows `Up` (not `Restarting`).

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban deployment uses a dual-plane architecture on `infra-pi-01.home`:

| Plane | Port | Workspace |
|---|---|---|
| Prod (`main`) | `:8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop`) | `:8089` | `/mnt/telemetry-data/kanban-dev` |

Deploy commands:

```bash
# Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod
# Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev
# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are persisted into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Scout & Surgeon Pipeline

The 3-tier [AST](/06-learning/how-rag-works) editing workflow operates across dedicated nodes:

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116`) | AST/Contract map |
| Scout | `z170n` (`192.168.1.103`) | Target slice ID |
| Surgeon | `agx-orin` (`192.168.1.128`) | Edit generation |

Verified diffs are written to `~/lab-runner/.pending_tools/` and require human approval via the web UI before applying.

## Deployment & Wiring

### Service Bringup SOP

1. **Select node** from inventory based on service requirements (CPU, [RAM](/glossary#ram), [GPU](/glossary#gpu)).
2. **Prepare directory** on the target node (e.g., `/opt/<service>`).
3. **Deploy** via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`).
4. **Start & enable** using the appropriate init system ([systemd](/glossary#systemd) or [OpenRC](/glossary#openrc)).
5. **Verify** service status, logs, and health checks.

Post-deployment: commit to `homelab-iac`, update wiki, and run `wiki_manage` with `action="reindex"`.

### OtterWiki Migration

```bash
# 1. Stop container on source
docker-compose -f /opt/otterwiki/docker-compose.yml down
# 2. Sync data
rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/
# 3. Update hosts in otterwiki.yml and pihole.yml, then verify
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

### EE-Kanban Gotchas

- **Diskless Alpine OpenRC**: Store deploy keys on persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) since `HOME` is unset for background daemons.
- **Git directory copying**: Use `tar --exclude=.git` piped over SSH instead of `scp -r` to avoid read-only `.git/objects` failures.
- **`pkill -f` self-termination**: Pass Python snippets via stdin that filter `os.getpid()` to avoid killing the SSH shell.
- **Caddy `{uri}` in Ansible**: Use `ansible -m script` or `blockinfile` instead of inline `-a` strings containing Jinja2-conflicting syntax.

### Networking Invariants

- Keep Caddy on `network_mode: host` (Pi-hole UI on `:8080`/`:8443`) so Tailscale subnet clients route directly without Docker `userland-proxy` stalls.
- Ensure `pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **DNS** | Domain Name System — translates human-readable domain names to IP addresses. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network.

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:56 PM EST.*
