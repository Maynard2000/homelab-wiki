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

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py`) extends Ansible operations with a 3-tier AST code-editing workflow across the cluster, enabling safe multi-file edits with syntax and contract verification before any file is modified on disk.

## Configuration & Components

### Inventory & Connection Rules

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be `local` only on the control node itself — never on remote targets. Stale `host_vars/` files can silently override `hosts.yml` settings and cause playbooks to execute locally on `ai-master` instead of reaching the intended remote node.

**Verified connection pattern:**

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

Always run a ping test before executing new staging playbooks.

### Node Inventory

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub, SSH key source |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Pi, Docker, port 8080 reserved |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine, `apk` + OpenRC, no systemd |

SSH key used across all nodes: `/home/maynard/.ssh/id_ed25519_homelab`. Both `sandbox-pi` and `appliance-pi` connect over passwordless SSH with passwordless `sudo` active.

### Platform-Specific Module Rules

- **Alpine Linux** (`appliance-pi`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services. No `systemd` units exist.
- **ARM64 nodes** (`sandbox-pi`): Always verify container images support `linux/arm64` before deploying. Use `community.docker.docker_container` (not `ansible.builtin.docker_container`, which is invalid). Docker port mappings follow `HOST:CONTAINER` syntax.
- **Port conflicts**: Port `8080` is occupied on `sandbox-pi` by a `python3` service. Use `8088` for sandbox staging. Always check `ss -tulpn` before assigning ports.

### `profile_infra.yaml`

This file is parsed by `lab-runner/tools/_wiki_planner.py` to enumerate cluster nodes. It must remain declarative — listing roles and intended services only. The planner iterates `nodes` (dict or list), sanitizes hostnames, and generates per-node wiki stubs.

## Deployment & Wiring

### Playbook Execution

Run playbooks from `ai-master` against the inventory:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/<playbook>.yml
```

For dry-run validation (especially before migrations):

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

### OtterWiki Migration Procedure

1. **Stop** the container on the source node: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync** data with `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. **Update** `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`
4. **Verify** `http://wiki.home` loads and logins work, then decommission old host

### EE Kanban Deployment Gotchas

The `ee-kanban` service runs on diskless Alpine (`infra-pi-01.home:8088`) backed by `/mnt/telemetry-data/kanban`. Key operational lessons:

- **OpenRC background processes** fail with `exit status 255` when `HOME` is unset. Store deploy keys on the persistent mSATA mount and pass explicit `-o StrictHostKeyChecking` flags.
- **`scp -r` fails** on re-deploys due to read-only `.git/objects/*` files. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Remote `pkill -f 'http.server 8095'` kills its own SSH shell. Use a Python snippet via `stdin` that filters `int(p) != os.getpid()` and launches with `subprocess.Popen(..., start_new_session=True)`.
- **Caddy `{uri}` in Ansible `-a` strings** triggers Jinja2 template errors. Use `ansible -m script` or `ansible.builtin.blockinfile` instead.

### Scout & Surgeon Workflow

The `scout_and_surgery(repo="...", task="<spec>")` tool maps AST/Web contracts on `orin-nano`, scouts target slices on `z170n`, drafts verified edits on `agx-orin`, and stages a unified diff for human approval before modifying any file. This prevents accidental breakage during multi-file refactors across heterogeneous nodes.

### SSH Key Rotation

If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) to IP addresses |
| **NIC** | Network Interface Card — physical or virtual network hardware (e.g., `enp9s0`) |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to `systemd`) |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux |
| **Jinja2** | Python templating engine used by Ansible for dynamic variable interpolation |
| **rsync** | A file synchronization tool that transfers only changed data, preserving permissions |
| **Hub-and-spoke** | Architecture where one central

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:30 PM EST.*
