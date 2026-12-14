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

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be `local` only on the control node itself — never on remote targets. Stale `host_vars/` files can silently override `hosts.yml` settings and cause playbooks to execute on the wrong machine.

**Verified inventory path:** `/home/maynard/.hermes/inventories/sandbox/hosts.yml`

**SSH key:** `/home/maynard/.ssh/id_ed25519_homelab` — deployed via `ssh-copy-id` to all targets.

### Node-Specific Constraints

| Node | OS / Arch | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi | Verify images support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux | `apk` + OpenRC, no `systemd` |
| `ai-master` (`192.168.1.102`) | Control node | `ansible_connection: local` only here |

For `appliance-pi`, use `community.general.apk` for packages and `ansible.builtin.service` for service management. For `sandbox-pi`, use `community.docker.docker_container` (not `ansible.builtin.docker_container`, which is invalid). Docker port mappings must follow `HOST:CONTAINER` order.

### Port Reservations

Avoid port `8080` on `sandbox-pi` — a `python3` service already binds `0.0.0.0:8080`. Use `8088` or higher for sandbox staging. Always run `ss -tulpn` before assigning new ports.

### Pre-Flight Verification

Before running any new playbook against a target, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

If a host key changes (e.g., after reimaging), run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

## Deployment & Wiring

### Playbook Execution

Run playbooks with dry-run checks first:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

For HTTP endpoint verification from remote nodes, delegate checks to `localhost` (`ai-master`) using `delegate_to: localhost` with `ansible.builtin.uri`.

### OtterWiki Migration Runbook

1. **Stop container on source:** `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync data:** `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. **Update playbooks:** Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`
4. **Verify:** Confirm `http://wiki.home` loads and logins correctly, then decommission old host

### Scout & Surgeon Pipeline

The Scout & Surgeon workflow enables safe multi-file code edits across the cluster without direct disk modification until human approval:

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116`) | AST/contract mapping |
| Scout | `z170n` (`192.168.1.103`) | Target slice identification |
| Surgeon | `agx-orin` (`192.168.1.128`) | Edit generation |
| Verify | `ai-master` (`192.168.1.102`) | Syntax & diff staging |

The pipeline packages the repo, streams it to `orin-nano` for AST mapping, identifies minimal edit slices via `z170n`, generates search/replace hunks on `agx-orin`, then verifies the patched tree in a temp directory (`/tmp/raphael_surgery_*`). Any patch introducing a `PYTHON_SYNTAX_ERROR` is rejected. Verified diffs are written to `~/lab-runner/.pending_tools/` and require explicit **Approve & Apply Patch** in the web UI before live files are modified.

### Operational Guardrails

- All resolved tickets must be marked `"closed"` in `tickets.json` for accurate status tracking.
- `profile_infra.yaml` is parsed by `_wiki_planner.py` to auto-generate wiki pages per node — keep it declarative and role-focused.
- Never hardcode mutable hardware identifiers in any playbook, systemd unit, or inventory variable.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **DNS** | Domain Name System — translates domain names to IP addresses; Pi-hole provides network-wide DNS with ad blocking |
| **YAML** | YAML Ain't Markup Language — human-readable data serialization format used for Ansible inventories and configs |
| **ARM64** | 64-bit ARM architecture — used by Raspberry Pi 4/5 and NVIDIA AGX Orin |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to `systemd`) |
| **rsync** | Remote sync utility — efficiently transfers and synchronizes files between hosts |
| **Hub-and-spoke** | Network topology where a central node (`ai-master`) controls and communicates with all edge nodes |
| **Flux-Resilient** | Design principle ensuring playbooks survive hardware changes by never hardcoding mutable state |
| **Dry-run** | Execution mode (`--check --diff`) that shows what changes would be made without applying them |
| **Delegate_to** | Ansible directive to run a task on a different host than the playbook target |

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:40 PM EST.*
