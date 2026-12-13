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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: **`host_vars` files override inventory settings**. A stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently redirected playbooks to run on `ai-master` instead of the intended remote node. Always verify connection mode before executing playbooks.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | Port `8080` reserved; use `8088` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | No `systemd`; use `community.general.apk` |

### Flux-Resilient Playbook Standard

Playbooks and `profile_infra.yaml` must **never hardcode mutable hardware state** — RAM size, DIMM counts, GPU model, `/dev/sd*`/`/dev/nvme*` paths, or NIC names like `enp9s0`/`eth0`. Keep `profile_infra.yaml` declarative for roles and intended services only.

### Scout & Surgeon Pipeline

The code-editing pipeline operates across three inference nodes:

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract mapping |
| Scout | `z170n` (`192.168.1.103:8080`) | Minimal slice identification |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Edit hunk generation |

Verified diffs are staged to `~/lab-runner/.pending_tools/` and require explicit human approval via the web UI before any file is modified.

## 3. Deployment & Wiring

### SSH & Connectivity

All Ansible connections use SSH with the key `/home/maynard/.ssh/id_ed25519_homelab`. If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Pre-Flight Checks

Before running any playbook against sandbox nodes:

```bash
ansible -i ~/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH reachability and correct connection mode. On `sandbox-pi`, always run `ss -tulpn` before assigning container ports to avoid conflicts.

### Playbook Execution Patterns

For production nodes, dry-run with check mode and diff output:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/<playbook>.yml --check --diff
```

For container deployments on sandbox nodes, use `community.docker.docker_container` (not `ansible.builtin.docker_container`) and map ports as `HOST:CONTAINER`. Delegate HTTP verification to `localhost` (`ai-master`) via `delegate_to: localhost` to confirm end-to-end LAN reachability.

### Migration Runbook (OtterWiki Example)

Service migrations follow a four-step pattern:

1. **Stop** the container on the source node (`docker-compose down`).
2. **Sync** data with `rsync -aHAX --numeric-ids` preserving UIDs/GIDs.
3. **Update** Ansible playbooks — change `hosts:` in the service playbook and upstream IP in dependent playbooks (e.g., `pihole.yml`). Verify with `--check --diff`.
4. **Verify** the service loads correctly, then clean up the old host.

### Ticket Management

Resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking. Large tool outputs are spooled to disk with secret redaction to prevent credential leakage in logs.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and targeted editing. |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer. |
| **YAML** | YAML Ain't Markup Language — human-readable data format used for Ansible inventories and configs. |
| **ARM64** | 64-bit ARM processor architecture used by Raspberry Pi and Jetson devices. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as a lightweight alternative to systemd. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **hub-and-spoke** | Architecture where one central node (hub) manages and pushes config to all others (spokes). |
| **host_vars** | Ansible variable files scoped to a specific host; they override inventory-level settings. |
| **delegate_to** | Ansible directive that runs a task on a different host than the current play target. |
| **check mode** | Ansible `--check` flag that simulates a run without making changes (dry run). |
| **rsync** | A file synchronization tool that efficiently transfers only changed data between hosts. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux. |
| **Scout & Surgeon** | A multi-stage AI pipeline that maps, scouts, and generates code edits with human approval. |
| **hot-reload** | Reloading a running service or registry without restarting the entire process. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:15 AM EST.*
