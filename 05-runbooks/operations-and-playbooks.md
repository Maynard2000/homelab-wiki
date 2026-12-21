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

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml`. Preserve `# BEGIN/END ANSIBLE MANAGED KANBAN ROUTE` markers so `deploy-ee-kanban.yml` remains idempotent. Always trigger `docker restart caddy` after Caddyfile edits and verify `docker ps` shows `Up` (not `Restarting`).

### EE-Kanban Dual-Instance CI/CD

| Plane | Host & Port | Branch |
|---|---|---|
| Prod | `infra-pi-01.home` (`:8088`) | `main` |
| Dev | `infra-pi-01.home` (`:8089`) | `develop` |

Deploy commands from `~/homelab-iac`:

```bash
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

Persistence: OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

## Deployment & Wiring

### Service Bringup SOP

1. **Select Node** from inventory based on service requirements (CPU, [RAM](/glossary#ram), [GPU](/glossary#gpu)).
2. **Prepare Directory** on the target node (e.g., `/opt/<service>`).
3. **Deploy** via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`).
4. **Start & Enable** using the appropriate init system ([systemd](/glossary#systemd) or [OpenRC](/glossary#openrc)).
5. **Verify** service status, logs, and health check.

Post-deployment: commit to `homelab-iac`, update wiki, and reindex Qdrant RAG via `wiki_manage` with `action="reindex"`.

### OtterWiki Migration

```bash
# Stop source container
docker-compose -f /opt/otterwiki/docker-compose.yml down
# Sync data preserving UIDs
rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/
# Dry-run updated playbook
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

Update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml` to the new target.

### Scout & Surgeon Pipeline

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract map |
| Scout | `z170n` (`192.168.1.103:8080`) | Identify target slices |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Generate edits |
| Verify | `ai-master` → `orin-nano` | Syntax & contract check |
| Approve | Web UI | Human gate before apply |

### Key Gotchas

- **Diskless Alpine OpenRC**: Store deploy keys on persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass `-o StrictHostKeyChecking=no` since `HOME` is unset.
- **`scp -r` on `.git/` dirs**: Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` to avoid read-only `.git/objects` failures.
- **Caddy `{uri}` in Ansible `-a`**: Use `ansible -m script` or `blockinfile` instead of inline shell strings containing `{uri}`.
- **Pi-hole v6 `dns.hosts`**: Output is unquoted bracketed format; strip `[`/`]`, split on `,`, write back as JSON array.
- **`pkill -f` self-termination**: Pass a Python snippet via `stdin` that filters `int(p) != os.getpid()` and uses `start_new_session=True`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — structured representation of source code used for programmatic analysis and editing |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated build, test, and deploy pipelines |
| **CICD** | Same as CI/CD |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FTL** | Pi-hole's Fast Telemetry engine (the core daemon) |
| **IaC** | Infrastructure as Code — managing infrastructure via declarative, version-controlled files |
| **NIC** | Network Interface Card — physical or virtual network adapter |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-21 05:16 PM EST.*
