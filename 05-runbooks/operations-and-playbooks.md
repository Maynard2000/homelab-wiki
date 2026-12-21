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

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook. To add a new subdomain or node, update `VHOSTS` in `scripts/render_network_truth.py` or `inventory.ini` and run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

### Caddy & TLS Ownership

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml` on `pihole`. Preserve `# BEGIN/END ANSIBLE MANAGED KANBAN ROUTE` markers so `deploy-ee-kanban.yml` remains idempotent. Always trigger `docker restart caddy` after Caddyfile edits and verify `docker ps` shows `Up` plus `HTTP/2 200`.

### EE-Kanban Dual-Instance Deployment

| Environment | Host & Port | Branch |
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

Persistence: OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### OtterWiki Migration

To migrate OtterWiki between nodes: stop the container (`docker-compose down`), sync data with `rsync -aHAX --numeric-ids`, update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `--check --diff` before applying.

## Deployment & Wiring

### Service Bringup SOP

1. **Select Node** from inventory based on service requirements (CPU, RAM, [GPU](/glossary#gpu)).
2. **Prepare Directory** on the target node (e.g., `/opt/<service>`).
3. **Deploy** via the relevant [Ansible](/glossary#ansible) playbook.
4. **Start & Enable** using the appropriate init system ([systemd](/glossary#systemd) or [OpenRC](/glossary#openrc)).
5. **Verify** service status, logs, and health checks.
6. **Post-Deploy Hygiene**: commit to `homelab-iac`, update wiki, reindex Qdrant RAG.

### Known Gotchas

- **Diskless Alpine OpenRC**: `HOME` is unset; store deploy keys on persistent mounts and pass `-o StrictHostKeyChecking` explicitly.
- **`scp -r` on `.git/objects`**: Use `tar --exclude=.git` piped over SSH instead.
- **`pkill -f` self-termination**: Filter by PID and launch via `subprocess.Popen(..., start_new_session=True)`.
- **Caddy `{uri}` in Ansible `-a`**: Use `ansible -m script` or `blockinfile` instead of inline shell strings.
- **Pi-hole v6 `dns.hosts`**: Output is unquoted bracketed format; strip brackets, split on comma, write back as JSON array.

### Networking Invariants

Keep Caddy on `network_mode: host` (Pi-hole web UI on `:8080`/`:8443`, `dns.listeningMode = ALL`) so Tailscale subnet clients route directly. Ensure `pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CICD** | Continuous Integration / Continuous Delivery — automated pipelines that build, test, and deploy code changes. |
| **DNS** | Domain Name System — translates human-readable hostnames (e.g., `kanban.home`) into IP addresses. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **FTL** | Pi-hole's Fast Telemetry Layer — the core DNS engine that handles query resolution and blocking. |
| **IAC** | Infrastructure as Code — declaring server configs in version-controlled files rather than manual setup. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd). |
| **RAG** | Retrieval-Augmented Generation — indexing documents into a vector database so an LLM can search them for context. |
| **RCA** | Root Cause Analysis — the process of identifying why a bug or failure occurred. |
| **SOP** | Standard Operating Procedure — a documented step-by-step process for repeatable tasks. |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS); Caddy handles TLS termination here. |
| **VHOSTS** | Virtual Hosts — a mapping of domain names to internal services, managed in `render_network_truth.py`. |
| **Hub-and-Spoke

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:22 PM EST.*
