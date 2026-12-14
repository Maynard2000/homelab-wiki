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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be `local` only on the control node itself — never on remote targets. A stale `host_vars/sandbox-pi.yml` override once caused playbooks to execute locally on `ai-master` instead of SSH-ing to `sandbox-pi` (`192.168.1.99`).

**Verified connection pattern:**

| Node | Connection | Key |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | SSH | `id_ed25519_homelab` |
| `appliance-pi` (`192.168.1.167`) | SSH | `id_ed25519_homelab` |

Always run a connectivity check before executing playbooks:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### Node-Specific Constraints

- **`sandbox-pi` (`192.168.1.99`):** ARM64 Raspberry Pi. Always verify container images support `linux/arm64`. Port `8080` is occupied by an existing `python3` service — use `8088` or higher for sandbox staging.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux with `apk` + OpenRC (no `systemd`, busybox userland). Use `community.general.apk` for packages and `ansible.builtin.service` for service management.

### Module Gotchas

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- Docker port mappings follow `HOST:CONTAINER` order.
- Verify HTTP endpoints from `ai-master` via `delegate_to: localhost` when testing LAN reachability.
- Check `ss -tulpn` before assigning sandbox ports to avoid conflicts.

### SSH Key Management

If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Deployment & Wiring

### Running Playbooks

Execute playbooks with dry-run validation first:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

### OtterWiki Migration Runbook

1. **Stop container on source:** `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync data:** `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. **Update playbooks:** Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`
4. **Verify:** Confirm `http://wiki.home` loads pages and logins correctly

### EE Kanban Deployment

Deploys `ee-kanban` onto diskless Alpine (`infra-pi-01.home:8088`) backed by `/mnt/telemetry-data/kanban`. Key operational lessons:

- **Diskless Alpine OpenRC:** Store deploy keys on persistent mSATA mount (`/mnt/telemetry-data/kanban/.ssh/id_ed25519`) and pass `-o StrictHostKeyChecking` flags since `HOME` is unset for background processes.
- **Git directory copying:** Stream via `tar --exclude=.git -cf - -C <src> . | ssh ... tar -xf - -C <dst>` to avoid read-only `.git/objects` permission errors.
- **`pkill -f` self-termination:** Pass a Python snippet via stdin that filters `int(p) != os.getpid()` and launches with `subprocess.Popen(..., start_new_session=True)`.
- **Caddy `{uri}` in Ansible:** Use `ansible -m script` or `blockinfile` instead of inline `-a` strings containing `{uri}` (Jinja2 conflict).

### Pi-hole v6 Configuration

The `pihole-FTL --config dns.hosts` output uses unquoted bracketed format. Parse by stripping `[`/`]`, splitting on `,`, and writing back via `pihole-FTL --config dns.hosts '<json_array>'`. Keep `playbooks/pihole.yml` as the source of truth.

### Flux-Resilient Standard (Enforcement)

Never hardcode mutable hardware state in any playbook, `profile_infra.yaml`, or systemd unit. This includes RAM size, DIMM counts, GPU model, `/dev/sd*`/`/dev/nvme*` paths, or NIC names like `enp9s0`/`eth0`. Hardware discovery is handled dynamically at runtime.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **YAML** | YAML Ain't Markup Language — human-readable data serialization format used for Ansible inventories and configs |
| **OpenRC** | Dependency-based init system used by Alpine Linux (replaces `systemd`) |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux |
| **rsync** | Remote Synchronize — tool for efficient file transfer with delta encoding |
| **Jinja2** | Template engine used by Ansible for dynamic content generation in playbooks |
| **Flux-Resilient** | Design principle: never hardcode mutable hardware facts; discover them at runtime |
| **Hub-and-spoke** | Network topology where one central node (hub) manages multiple edge nodes (spokes) |
| **`host_vars`** | Ansible variable files scoped to a specific host; override group/inventory-level settings |
| **`delegate_to`** | Ansible directive to run a task on a different host

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:28 AM EST.*
