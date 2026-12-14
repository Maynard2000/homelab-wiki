# Ansible Deployment & Operational Runbooks

## Purpose & Architecture

Ansible serves as the primary configuration management and deployment engine for the homelab cluster. Playbooks live in `~/homelab-iac/playbooks/` and target nodes defined in `~/homelab-iac/inventory.ini`. The architecture follows a hub-and-spoke model: `ai-master` (`192.168.1.102`) acts as the Ansible control node, pushing configurations over SSH to edge nodes running diverse operating systems — from ARM64 Raspberry Pis to Alpine Linux appliances.

The system enforces a **Flux-Resilient Hardware Standard**: mutable hardware state (RAM size, DIMM counts, GPU models, `/dev/sd*` paths, NIC names like `enp9s0`) is never hardcoded in `profile_infra.yaml`, playbooks, or systemd units. The `profile_infra.yaml` file remains declarative for roles and intended services only.

Key playbooks in active use:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Provision AGX Orin node |
| `pihole.yml` | Deploy Pi-hole DNS |
| `sync-network-truth.yml` | Reconcile network state |
| `otterwiki.yml` | Deploy OtterWiki service |
| `remove-gpt-sovits.yml` | Tear down GPT-SoVITS |

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py`) extends Ansible operations with a 3-tier AST code-editing workflow across the cluster. It maps AST/Web contracts on `orin-nano`, scouts target slices on `z170n`, drafts verified edits on `agx-orin`, and stages a unified diff for human approval before modifying any file on disk.

## Configuration & Components

### Inventory & Connection Rules

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be `local` only on the control node itself — never on remote targets. A stale `host_vars/sandbox-pi.yml` override once caused playbooks to execute locally on `ai-master` instead of SSH-ing to `sandbox-pi`.

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64, Docker |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, OpenRC |

SSH key used across nodes: `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on sandbox and appliance nodes.

### Module & Collection Pitfalls

- **Docker modules**: Always use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist.
- **Alpine packages**: Use `community.general.apk` and `ansible.builtin.service` (OpenRC, no `systemd`).
- **ARM64 images**: Always verify container images support `linux/arm64` before deploying to `sandbox-pi`.
- **Port mappings**: Docker port syntax is `HOST:CONTAINER`. Avoid port `8080` on `sandbox-pi` (occupied by a `python3` service); use `8088` instead.

### Jinja2 & Shell Escaping

Passing Caddy redirect strings like `{uri}` inside `ansible -m shell -a` triggers Jinja2 template syntax errors. Use `ansible -m script` or `ansible.builtin.blockinfile` in playbooks instead of inline `-a` strings containing curly-brace variables.

## Deployment & Wiring

### Pre-Flight Checks

Before running any playbook against a remote node:

1. **Ping test**: `ansible -i <inventory> <group> -m ping` — confirms SSH connectivity.
2. **Port audit**: Run `ss -tulpn` on the target to verify no port collisions.
3. **Inventory audit**: Confirm no stale `host_vars` overrides exist that set `ansible_connection: local`.

### Known Hosts & Key Rotation

If a node's IP changes or the host key rotates, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Service Migration (OtterWiki Example)

1. Stop container on source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`
4. Dry-run: `ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml --check --diff`
5. Apply and verify `http://wiki.home` loads correctly.

### EE Kanban Deployment Gotchas

- **Diskless Alpine OpenRC**: Background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass `-o StrictHostKeyChecking=no`.
- **`scp -r` on git repos**: Fails on read-only `.git/objects/*` files. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>`.
- **`pkill -f` self-termination**: Remote `pkill -f 'http.server 8095'` kills its own SSH shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `start_new_session=True`.
- **Pi-hole v6 `dns.hosts` format**: Output is unquoted bracketed items, not valid JSON. Strip `[`/`]`, split on `,`, and write back via `pihole-FTL --config dns.hosts '<json_array>'`.

### Ticket Lifecycle

All resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking. Large tool outputs are spooled and secrets are redacted automatically by the lab-runner pipeline.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **YAML** | YAML Ain't Markup Language — human-readable data serialization format used in Ansible inventories and playbooks |
| **Jinja2** | Templating engine used by Ansible to interpolate variables and logic into configuration files |
| **OpenRC** | Dependency-based init system used by Alpine Linux (replaces `systemd`) |
| **ARM64** | 64-bit ARM processor architecture (used by Raspberry Pi 4/5 and AGX Orin) |
| **`host_vars`** | Ansible directory for per-host variable overrides; can silently override inventory settings |
| **`rsync`** | File synchronization tool that efficiently transfers only changed data between locations |
| **Flux-Resilient Standard** | Homelab policy: never hardcode mutable hardware identifiers in configs; keep declarations role-based |
| **Scout & Surgeon** | 3-tier AST editing pipeline: scout targets → draft edits → human-approved patch application |
| **`apkovl`** | Alpine Linux overlay archive — persists customizations on diskless Alpine installations |
| **TLA** | Three-Letter Acronym — shorthand abbreviation like SSH, YAML, or IaC |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:15 AM EST.*
