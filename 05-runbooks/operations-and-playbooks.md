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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be `local` only on the control node itself — never on remote targets. A stale `host_vars/sandbox-pi.yml` override once caused playbooks to execute locally on `ai-master` instead of SSH-ing to the target.

| Node | Role | OS / Notes |
|---|---|---|
| `ai-master` (`192.168.1.102`) | Control node | Ansible hub |
| `sandbox-pi` (`192.168.1.99`) | Staging | ARM64 Raspberry Pi |
| `appliance-pi` (`192.168.1.167`) | Edge | Alpine Linux, OpenRC |

SSH key used across all nodes: `/home/maynard/.ssh/id_ed25519_homelab`. Passwordless `sudo` and Docker access are active on both Pi nodes.

### Platform-Specific Modules

Different operating systems require different Ansible modules:

- **Alpine Linux** (`appliance-pi`): Use `community.general.apk` for packages and `ansible.builtin.service` for OpenRC services. No `systemd` is available.
- **ARM64 Raspberry Pi** (`sandbox-pi`): Always verify container images support `linux/arm64`. Use `community.docker.docker_container` (not `ansible.builtin.docker_container`, which is invalid).
- **Docker port mappings**: Must follow `HOST:CONTAINER` syntax. Avoid port `8080` on `sandbox-pi` — a `python3` service already binds `0.0.0.0:8080`. Use `8088:80` instead.

### Profile Infrastructure

`profile_infra.yaml` is parsed by `_wiki_planner.py` to enumerate nodes and generate per-host wiki pages. The file is kept declarative — roles and intended services only — with no mutable hardware facts.

## Deployment & Wiring

### Pre-Flight Checks

Before running any playbook against a new target:

1. **Ping test**: `ansible -i <inventory> <group> -m ping` — confirms SSH connectivity.
2. **Port audit**: Run `ss -tulpn` on the target to identify occupied ports.
3. **Host vars audit**: Check for stale `host_vars/` overrides that may set `ansible_connection: local`.

### Dry Runs & Verification

Always validate with `--check --diff` before applying:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

HTTP endpoint checks are delegated to `localhost` (`ai-master`) via `delegate_to: localhost` to verify end-to-end LAN reachability from the control node.

### Known Hosts & SSH Key Management

When a node's IP changes, remove the stale entry on `ai-master`:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R <ip>
```

Then verify via `discover_nodes` (which updates `inventory.json`) and commit with `git_sync`.

### OtterWiki Migration Procedure

1. Stop container: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify `http://wiki.home` loads correctly, then decommission old host

### EE Kanban Deployment Gotchas

- **Diskless Alpine OpenRC**: Background processes fail with `exit status 255` because `HOME` is unset. Store deploy keys on the persistent mount (`/mnt/telemetry-data/kanban/.ssh/`) and pass explicit `StrictHostKeyChecking` options.
- **Git directory copying**: `scp -r` fails on read-only `.git/objects/*` files. Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` instead.
- **`pkill -f` self-termination**: Remote `pkill -f` can match its own SSH shell. Use a Python snippet that filters `int(p) != os.getpid()` and launches via `subprocess.Popen(..., start_new_session=True)`.
- **Caddy `{uri}` in Ansible**: Inline `-a` strings containing `{uri}` trigger Jinja2 errors. Use `ansible -m script` or `blockinfile` instead.

### Scout & Surgeon Workflow

For code or UI edits in `lab-runner` or `homelab-iac`, invoke `scout_and_surgery(repo="...", task="<spec>")`. The pipeline maps contracts on `orin-nano`, scouts on `z170n`, drafts on `agx-orin`, and presents a unified diff for human approval (`Approve & Apply Patch`) before any file is modified.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) to IP addresses |
| **NIC** | Network Interface Card — physical or virtual network hardware (e.g., `enp9s0`) |
| **OpenRC** | A dependency-based init system used by Alpine Linux as a lightweight alternative to `systemd` |
| **`apkovl`** | Alpine Package Overlay — a tarball that persists customizations on diskless Alpine installations |
| **`rsync`** | Remote Sync — a tool that efficiently transfers and synchronizes files between hosts, preserving permissions |
| **`host_vars`** | Ansible directory for per-host variable overrides; highest precedence in variable resolution |
| **`--check --diff`** | Ansible flags

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:59 AM EST.*
