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

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml` on `pihole`. Caddy runs with `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. After `Caddyfile` edits, always trigger `docker restart caddy` and verify `docker ps` shows `Up` plus `HTTP/2 200` on the target domain.

### EE-Kanban Dual-Instance CI/CD

The EE-Kanban deployment uses a two-plane architecture on `infra-pi-01.home`:

| Plane | Port | Workspace |
|---|---|---|
| Prod (`main`) | `:8088` | `/mnt/telemetry-data/kanban` |
| Dev (`develop`) | `:8089` | `/mnt/telemetry-data/kanban-dev` |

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

### Scout & Surgeon Pipeline Stages

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract extraction |
| Scout | `z170n` (`192.168.1.103:8080`) | Target slice identification |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Edit generation |
| Verify | `ai-master` → `orin-nano` | Sandbox diff & syntax check |

Verified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json` and require explicit human approval via the web UI before any file is modified.

## Deployment & Wiring

### Service Bringup SOP

1. **Select node** from inventory based on service requirements (CPU, [RAM](/glossary#ram), [GPU](/glossary#gpu)).
2. **Verify port availability** and memory/VRAM budget.
3. **Create service directory** on the target node (e.g., `/opt/<service>`).
4. **Deploy via Ansible** playbook (`~/homelab-iac/playbooks/<service>.yml`).
5. **Start & enable** using the appropriate [init system](/glossary#init-system) ([systemd](/glossary#systemd) or [OpenRC](/glossary#openrc)).
6. **Verify** service status, logs, and health check.
7. **Commit** changes to `homelab-iac`, update wiki, and reindex Qdrant RAG.

### OtterWiki Migration Procedure

1. Stop container: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify with `--check --diff`, then apply and confirm `http://wiki.home` loads

### Known Gotchas

- **Diskless Alpine OpenRC**: `HOME` is unset for background daemons. Store deploy keys on persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` on `.git/objects`**: Read-only `0444` files cause exit code `1`/`255`. Use `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Remote command string matches its own process. Filter with `int(p) != os.getpid()` and launch via `subprocess.Popen(..., start_new_session=True)`.
- **Caddy `{uri}` in Ansible `-a`**: Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead of inline shell strings.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip `[`/`]`, split on `,`, write back as proper JSON array.

### Post-Deployment Hygiene

- Commit all changes to the `homelab-iac` repository.
- Link the runbook in `home.md` and update the `services/` section.
- Run `wiki_manage` with `action="reindex"` to update the Qdrant RAG index.

## Learning Corner: Acronyms (TLAs

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:08 PM EST.*
