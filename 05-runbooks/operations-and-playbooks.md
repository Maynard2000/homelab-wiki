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

`deploy-cloudflare-https.yml` is the **sole owner** of `/opt/infra/caddy/Caddyfile` and `/opt/infra/docker-compose.yml` on `pihole`. Caddy runs with `network_mode: host` so Tailscale subnet clients route directly without Docker `userland-proxy` stalls. Always trigger `docker restart caddy` after Caddyfile edits and verify `docker ps` shows `Up` (not `Restarting`).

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
ansible-playbook -i inventory.ini deploy-ee-kanban.yml \
  -e target_env=dev -e git_branch=fix/<branch>
```

OpenRC scripts, `/opt/ee-kanban-runner*`, and `/etc/sudoers.d/ee-kanban-dev` are persisted into `infra-pi-01.apkovl.tar.gz` on `pihole.home`.

### Scout & Surgeon Pipeline

The 3-tier [AST](/06-learning/how-rag-works) editing workflow executes across dedicated nodes:

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract mapping |
| Scout | `z170n` (`192.168.1.103:8080`) | Target slice ID |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Edit generation |

Verified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json` and require human approval via the web UI before any file is modified.

## Deployment & Wiring

### Service Bringup SOP

1. **Select node** from inventory based on service requirements (CPU, [RAM](/glossary#ram), [GPU](/glossary#gpu)).
2. **Verify port availability** and memory/VRAM budget on the target.
3. **Create service directory** on the node (e.g., `/opt/<service>`).
4. **Deploy via Ansible** playbook (`~/homelab-iac/playbooks/<service>.yml`).
5. **Start and enable** the service using the appropriate init system ([systemd](/glossary#systemd) or [OpenRC](/glossary#openrc)).
6. **Verify** health checks and review logs.
7. **Commit** changes to `homelab-iac`, update wiki, and reindex Qdrant RAG.

### OtterWiki Migration

Stop the container on the source node, sync data with `rsync -aHAX --numeric-ids`, update `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `--check --diff` before applying.

### Common Gotchas

- **Diskless Alpine `HOME` unset**: OpenRC background processes fail with exit 255. Store deploy keys on the persistent mSATA mount and pass `-o StrictHostKeyChecking` explicitly.
- **`scp -r` over `.git/objects`**: Read-only `0444` files cause failures. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: The remote command string matches its own process. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()`.
- **Caddy `{uri}` in Ansible `-a` strings**: Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.
- **Pi-hole v6 `dns.hosts` format**: Unquoted bracketed output breaks `json.loads()`. Strip brackets, split on commas, and write back as a JSON array.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines that build, test, and deploy code changes. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `kanban.home`) into IP addresses. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NIC** | Network Interface Controller — hardware or virtual network adapter (e.g., `enp9s0`,

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:27 PM EST.*
