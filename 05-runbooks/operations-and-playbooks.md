# Ansible Deployment & Operational Runbooks

## 1. Purpose & Architecture

The homelab uses **Ansible** as its primary configuration management and deployment engine. All playbooks live under `~/homelab-iac/playbooks/` and target a heterogeneous fleet of ARM64 and x86 nodes — from Raspberry Pis to NVIDIA Jetson Orin modules. The architecture follows a **hub-and-spoke** model: `ai-master` (`192.168.1.102`) acts as the Ansible control node, pushing playbooks over SSH to every managed host.

Two distinct deployment tiers exist:

- **Production nodes** — managed via `~/homelab-iac/inventory.ini` with full systemd-based services.
- **Sandbox nodes** — `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) use a separate inventory at `~/.hermes/inventories/sandbox/hosts.yml` with stricter constraints (ARM64-only images, Alpine/OpenRC on `appliance-pi`).

A persistent engineering log (`docs/LESSONS.md`) records every deployment mistake and verified fix, creating an institutional memory that prevents repeat failures.

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py`) extends Ansible's reach into code editing. It uses a 3-tier execution model across `orin-nano`, `z170n`, and `agx-orin` to map ASTs, scout minimal edit slices, and generate verified search/replace hunks — all gated behind human approval before any file is touched.

## 2. Configuration & Components

### Inventory Structure

| Inventory | Path | Target Nodes |
|---|---|---|
| Production | `~/homelab-iac/inventory.ini` | All homelab hosts |
| Sandbox | `~/.hermes/inventories/sandbox/hosts.yml` | `.99`, `.167` |

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: **always verify `ansible_connection` is SSH (never `local`)** before running playbooks against sandbox nodes. A stale `host_vars/sandbox-pi.yml` override once caused playbooks to execute locally on `ai-master` instead of remotely.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | Verify `linux/arm64` images |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | `apk` + `community.general.apk` |

### Flux-Resilient Playbook Standard

Never hardcode mutable hardware state (RAM size, DIMMs, GPU model, `/dev/sd*` paths, or NIC names like `enp9s0`/`eth0`) in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only.

### Scout & Surgeon Pipeline

| Stage | Host | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116`) | AST/contract mapping |
| Scout | `z170n` (`192.168.1.103`) | Minimal slice ID |
| Surgeon | `agx-orin` (`192.168.1.128`) | Edit generation |

Verified diffs are staged to `~/lab-runner/.pending_tools/` and require explicit human approval via the web UI before any file is modified.

## 3. Deployment & Wiring

### Ports & Services

- **Port `8080`** is reserved on `sandbox-pi` (`192.168.1.99`) by an existing `python3` service. Use `8088` or higher for sandbox container mappings.
- Docker port mappings follow `HOST:CONTAINER` syntax. Always check `ss -tulpn` before assigning sandbox ports.
- HTTP endpoint verification is delegated to `localhost` (`ai-master`) via `delegate_to: localhost` to confirm end-to-end LAN reachability.

### SSH & Key Management

All sandbox nodes connect via passwordless SSH using `/home/maynard/.ssh/id_ed25519_homelab`. If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Playbook Execution Patterns

```bash
# Verify connectivity before any playbook run
ansible -i ~/.hermes/inventories/sandbox/hosts.yml sandbox -m ping

# Dry-run production playbooks
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

### Migration Runbook (OtterWiki Example)

1. Stop container: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in playbooks and upstream IP in `pihole.yml`
4. Verify with `--check --diff`, then apply and confirm `http://wiki.home` loads

### Module Gotchas

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`)
- On Alpine/OpenRC nodes, use `community.general.apk` and `ansible.builtin.service`
- Always mark resolved tickets as `"closed"` in `tickets.json`

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and targeted editing |
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **YAML** | YAML Ain't Markup Language — human-readable data format used for Ansible inventories and configs |
| **OpenRC** | A dependency-based init system used by Alpine Linux (alternative to systemd) |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux |
| **Hub-and-spoke** | Architecture where one central node (hub) controls and pushes configuration to all others (spokes) |
| **`delegate_to`** | Ansible directive to run a task on a different host than the current play target |
| **`--check --diff`** | Ansible flags for dry-run mode that show what changes would occur without applying them |
| **Flux-resilient** | Design principle: avoid hardcoding hardware-specific values that change between deployments |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:53 AM EST.*
