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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: **`host_vars` overrides take precedence over `hosts.yml`**. A stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently redirected playbooks to run on `ai-master` instead of the remote Pi. Always verify connectivity with `ansible -i <inventory> <group> -m ping` before running new playbooks.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | Port `8080` reserved; ARM64 images only |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | No `systemd`; use `community.general.apk` |
| `ai-master` (`192.168.1.102`) | Control node | SSH key auth; runs `discover_nodes` |

### Flux-Resilient Hardware Standard

Never hardcode mutable hardware state — RAM size, DIMM count, GPU model, `/dev/sd*`/`/dev/nvme*` paths, or NIC names like `enp9s0`/`eth0` — in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only.

### Scout & Surgeon Pipeline

The code-editing pipeline spans five stages across the cluster:

| Stage | Host | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract map |
| Scout | `z170n` (`192.168.1.103:8080`) | Minimal edit slices |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Search/replace hunks |
| Verify | `ai-master` → `orin-nano` | Syntax & contract check |
| Approve | Web UI | Human gate before apply |

## 3. Deployment & Wiring

### Ports & Services

- **Port `8080`** on `sandbox-pi` is occupied by a `python3` service. Use `8088` (or higher) for sandbox container mappings.
- Docker port mappings follow `HOST:CONTAINER` syntax. Always run `ss -tulpn` before assigning sandbox ports.
- HTTP endpoint verification is delegated to `localhost` (`ai-master`) via `delegate_to: localhost` using `ansible.builtin.uri`.

### SSH & Key Management

All remote nodes authenticate via `/home/maynard/.ssh/id_ed25519_homelab`. If a node's IP changes or its host key rotates, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` (which updates `inventory.json`) and commit with `git_sync`.

### Playbook Execution Patterns

**Dry-run with diff:**
```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

**Sandbox connectivity check:**
```bash
ansible -i ~/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

**Docker module usage:** Always use `community.docker.docker_container` (not `ansible.builtin.docker_container`).

### Migration Runbook (OtterWiki Example)

1. Stop container on source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify with `--check --diff`, then apply and confirm `http://wiki.home` loads correctly

### Ticket & Change Tracking

Resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking. Large tool outputs are spooled and secrets are redacted before logging.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and targeted editing |
| **Hub-and-spoke** | Architecture where one central node (hub) pushes configuration to all remote nodes (spokes) |
| **IaC** | Infrastructure as Code — managing servers via declarative files rather than manual setup |
| **OpenRC** | A dependency-based init system used by Alpine Linux as a lightweight alternative to systemd |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **`host_vars`** | Ansible variable files scoped to a single host; they override group-level and inventory-level settings |
| **`delegate_to`** | Ansible directive that runs a task on a different host than the current play target |
| **`--check --diff`** | Ansible flags for dry-run mode: `--check` simulates changes, `--diff` shows what would change |
| **Scout & Surgeon** | Multi-stage AI pipeline that maps code structure, identifies minimal edits, generates patches, and gates them behind human approval |
| **Flux-resilient** | Design principle: never hardcode hardware-specific values that can change between reboots or migrations |
| **`community.docker`** | Ansible community collection providing Docker modules (preferred over deprecated built-ins) |
| **`discover_nodes`** | Custom tool on `ai-master` that scans the network and updates `inventory.json` with live hosts

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:38 AM EST.*
