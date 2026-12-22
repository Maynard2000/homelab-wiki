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

`inventory.ini` + `scripts/render_network_truth.py` + `playbooks/sync-network-truth.yml` are the **only** owners of Pi-hole `dns.hosts`, `dhcp.hosts`, and `/etc/hosts`. Never add `pihole-FTL --config dns.hosts` tasks to `playbooks/pihole.yml` or any service playbook. To add a new subdomain, update `VHOSTS` in `render_network_truth.py` or `inventory.ini`, then run:

```bash
ansible-playbook playbooks/sync-network-truth.yml
```

### Caddy & Reverse Proxy

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml` on `pihole`. Caddy runs with `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. Always trigger `docker restart caddy` after Caddyfile edits and verify `docker ps` shows `Up` (not `Restarting`).

### EE-Kanban Dual-Instance CI/CD

| Plane | Host & Port | Branch |
|---|---|---|
| Prod | `infra-pi-01.home` (`:8088`) | `main` |
| Dev | `infra-pi-01.home` (`:8089`) | `develop` |

Deploy commands:

```bash
# Prod
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=prod
# Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev
# Specific PR branch to Dev
ansible-playbook -i inventory.ini deploy-ee-kanban.yml -e target_env=dev -e git_branch=fix/<branch>
```

Persistence: OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are committed into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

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

1. **Select Node** from inventory based on service requirements (CPU, [RAM](/glossary#ram), [GPU](/glossary#gpu)).
2. **Prepare Directory** — create `/opt/<service>` on the target node.
3. **Deploy** via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`).
4. **Start & Enable** using the appropriate init system (systemd or [OpenRC](/glossary#openrc)).
5. **Verify** — health check, review logs, confirm service status.

Post-deployment: commit to `homelab-iac`, link the runbook in `home.md`, and run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index.

### OtterWiki Migration

```bash
# 1. Stop container on source
docker-compose -f /opt/otterwiki/docker-compose.yml down
# 2. Sync data
rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/
# 3. Update hosts in otterwiki.yml and pihole.yml, then dry-run
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml --check --diff
# 4. Verify http://wiki.home loads correctly
```

### Common Gotchas & Fixes

- **Diskless Alpine OpenRC**: `HOME` is unset in background daemons. Store deploy keys on persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass `-o StrictHostKeyChecking` explicitly.
- **`scp -r` on `.git/objects`**: Read-only `0444` files cause failures. Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: The remote command string matches its own pattern. Pass a Python snippet via stdin that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline `-a` strings.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Tailscale & Networking Invariants

- Keep Caddy on `network_mode: host` (Pi-hole web UI on `:8080`/`:8443`, `dns.listeningMode = ALL`).
- Ensure `pihole` advertises `192.168.1.0/24` via `tailscale set --advertise-routes=192.168.1.0/24`.
- Verify Windows has no stale persistent routes

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:59 AM EST.*
