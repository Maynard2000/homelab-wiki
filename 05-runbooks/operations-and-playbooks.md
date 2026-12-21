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

### Caddy & Reverse Proxy

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml` on `pihole`. Caddy runs with `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. Always trigger `docker restart caddy` after Caddyfile edits and verify `docker ps` shows `Up` plus `HTTP/2 200`.

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban deployment uses a dual-plane architecture on diskless Alpine:

| Plane | Host & Port | Workspace |
|---|---|---|
| Prod (`main`) | `infra-pi-01.home:8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop`) | `infra-pi-01.home:8089` | `/mnt/telemetry-data/kanban-dev` |

Deploy commands from `~/homelab-iac`:

```bash
# Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod
# Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev
# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are persisted into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Service Bringup SOP

Every new service follows a standard procedure: select node from inventory, prepare directory (`/opt/<service>`), deploy via Ansible playbook, start and enable using the appropriate init system (systemd or OpenRC), then verify health and logs. Post-deployment hygiene requires a git commit to `homelab-iac`, wiki update, and Qdrant RAG reindex.

## Deployment & Wiring

### Ports & Network Invariants

- Pi-hole web UI: `:8080` / `:8443` with `dns.listeningMode = ALL`
- Caddy: host network mode (no port mapping needed)
- EE-Kanban Prod: `:8088`, Dev: `:8089`
- Tailscale must advertise `192.168.1.0/24` on `pihole`

### Diskless Alpine Gotchas

When deploying to diskless Alpine nodes, OpenRC background processes fail with `exit status 255` if `HOME` is unset or `/.ssh/known_hosts` is not writable. Store deploy keys on the persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking=no`. For file copies, stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` to avoid read-only `.git/objects` conflicts.

### OtterWiki Migration

Migrate OtterWiki by stopping the container (`docker-compose down`), syncing data with `rsync -aHAX --numeric-ids`, updating `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verifying with `--check --diff` before applying.

### Ansible Module Pitfalls

- **Caddy `{uri}` in `-a` strings**: Jinja2 template syntax errors occur. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- **`pkill -f` self-termination**: Remote command strings matching the pattern kill their own SSH shell. Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for building, testing, and shipping code |
| **CICD** | Same as CI/CD, written without slashes |
| **DNS** | Domain Name System — translates domain names (e.g., `kanban.home`) to IP addresses |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **FTL** | Pi-hole's Fast Telemetry Layer — the core DNS engine inside Pi-hole |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files |
| **NIC** | Network Interface Card — hardware providing network connectivity; named `enp9s0`, `eth0`, etc. |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:43 PM EST.*
