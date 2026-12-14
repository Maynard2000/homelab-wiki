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

## Configuration & Components

### Inventory & Connection Rules

The inventory uses standard YAML structure (`all → children → groups`) with SSH as the mandatory connection method. A critical lesson learned: `ansible_connection` must always be `local` only on the control node itself — never on remote targets. Stale `host_vars/` files can silently override `hosts.yml` settings and cause playbooks to execute on the wrong machine.

**Verified inventory path:** `/home/maynard/.hermes/inventories/sandbox/hosts.yml`

**SSH key:** `/home/maynard/.ssh/id_ed25519_homelab` — deployed via `ssh-copy-id` to all targets.

### Node-Specific Constraints

| Node | OS / Notes |
|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi, Docker, port 8080 reserved |
| `appliance-pi` (`192.168.1.167`) | Alpine, `apk` + OpenRC, no systemd |
| `ai-master` (`192.168.1.102`) | Control node, x86_64 |
| `orin-nano` (`192.168.1.116`) | AST mapper, port 8003 |
| `z170n` (`192.168.1.103`) | Scout LLM, port 8080 |
| `agx-orin` (`192.168.1.128`) | Surgeon LLM, port 8080 |

### Module Standards

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`)
- Use `community.general.apk` for Alpine package management
- Use `ansible.builtin.service` for OpenRC services on `appliance-pi`
- Docker port mappings follow `HOST:CONTAINER` syntax
- Always check `ss -tulpn` before assigning ports on sandbox nodes

### Pre-Flight Validation

Before running any new playbook against a target:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH connectivity and correct connection method before any state-changing tasks execute.

## Deployment & Wiring

### Running Playbooks

Standard execution pattern with dry-run validation:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/<playbook>.yml --check --diff
```

The `--check --diff` flags provide a safe preview of changes without modifying target state.

### Service Migration (OtterWiki Pattern)

When migrating services between nodes:

1. **Stop** the container: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync** data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. **Update** playbooks: Change `hosts:` in the playbook and upstream IPs in dependent services (e.g., `pihole.yml`)
4. **Verify**: Confirm `http://wiki.home` loads correctly post-deployment

### Host Key Management

When a node's IP changes or a host key rotates, remove the stale entry from `ai-master`:

```bash
ssh-keygen -f ~/.ssh/known_hosts -R <ip>
```

Then verify via `discover_nodes` (which updates `inventory.json`) and commit with `git_sync`.

### Scout & Surgeon Integration

Code edits to `lab-runner` or `homelab-iac` repositories flow through the 3-tier AST pipeline before touching disk:

1. **Map** (`orin-nano:8003`) — packages repo, returns AST/contract map
2. **Scout** (`z170n:8080`) — identifies minimal target slices
3. **Surgeon** (`agx-orin:8080`) — generates search/replace hunks
4. **Verify** (`ai-master`) — applies to temp dir, rejects syntax errors
5. **Approve** — human gate via web UI before live file modification

### Port Reservation Notes

- **Port 8080** on `sandbox-pi` (`192.168.1.99`) is occupied by a `python3` service — use `8088` or higher for sandbox staging
- HTTP endpoint verification delegates to `localhost` (`ai-master`) via `delegate_to: localhost` to confirm LAN reachability

### Ticket Hygiene

All resolved tickets must be marked `"status": "closed"` in `tickets.json` to maintain accurate tracking. The `lab-runner` system does not auto-close tickets.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files |
| **DNS** | Domain Name System — translates domain names to IP addresses; Pi-hole provides network-wide DNS filtering |
| **YAML** | Yet Another Markup Language — human-readable data serialization format used for Ansible inventories and configs |
| **AGX Orin** | NVIDIA Jetson AGX Orin — an ARM64 edge AI computer used as a Surgeon LLM node |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd) |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux |
| **rsync** | Remote Sync — a tool for efficiently transferring and synchronizing files between systems |
| **Flux-Resilient** | Design principle: never hardcode mutable hardware facts; keep configs declarative and hardware-agnostic |
| **host_vars** | Ansible variable files scoped to a specific host; can override group-level settings silently |
| **delegate_to** | Ansible directive that runs a task on a different host than the current play target |
| **dry-run** | Execution mode (`--check`) that previews changes without applying them |
| **hub-and-spoke** | Network topology where one central node (hub) manages multiple remote nodes (spokes) |

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:13 PM EST.*
