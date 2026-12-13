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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: **`host_vars` files override `hosts.yml` settings**. A stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently redirected playbooks to run on `ai-master` instead of the remote Pi. Always audit both files before running playbooks.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | Port `8080` taken; use `8088` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | No `systemd`; use `apk` + `service` |
| `ai-master` (`192.168.1.102`) | x86 Linux | Ansible control node |

### Flux-Resilient Playbook Standard

A core guardrail: **never hardcode mutable hardware state** — RAM size, DIMM count, GPU model, `/dev/sd*` or `/dev/nvme*` paths, or NIC names like `enp9s0`/`eth0` — in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only; treat hardware discovery as a runtime concern.

### Docker Module Usage

Always use `community.docker.docker_container` (not the nonexistent `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` order. Before assigning sandbox ports, verify availability with `ss -tulpn` on the target node.

## 3. Deployment & Wiring

### Pre-Flight Checks

Before any playbook run against sandbox nodes:

```bash
ansible -i ~/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH connectivity and that `ansible_connection` resolves to `ssh`, not `local`.

### SSH Key Management

- Private key: `/home/maynard/.ssh/id_ed25519_homelab`
- Both `sandbox-pi` and `appliance-pi` accept passwordless SSH with this key.
- If a node's IP changes or `known_hosts` is stale, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify via `discover_nodes` (which updates `inventory.json`), and commit with `git_sync`.

### Service Bringup Pattern

For production nodes, services are managed via **systemd units** deployed through Ansible playbooks. For `appliance-pi`, use `community.general.apk` for package management and `ansible.builtin.service` with OpenRC.

### Migration Runbook Example (OtterWiki)

A standard migration follows four steps:

1. **Stop** the container on the source node (`docker-compose down`).
2. **Sync** data with `rsync -aHAX --numeric-ids` to preserve UIDs/GIDs.
3. **Update** Ansible playbooks — change `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `pihole.yml`. Verify with `--check --diff`.
4. **Verify** the service loads correctly, then clean up the old host.

### Scout & Surgeon Pipeline

Code edits across `lab-runner` and `homelab-iac` follow a 5-stage pipeline:

| Stage | Host | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116`) | AST/contract mapping |
| Scout | `z170n` (`192.168.1.103`) | Minimal slice ID |
| Surgeon | `agx-orin` (`192.168.1.128`) | Edit generation |
| Verify | `ai-master` → `orin-nano` | Syntax/contract check |
| Approve | Web UI | Human gate |

Verified diffs are staged to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`. Files are only modified after explicit **Approve & Apply Patch** in the web UI, followed by automatic `reload_registry()` hot-reloading.

### Ticket Hygiene

All resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking. This is a standing guardrail enforced via `LESSONS.md`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used to understand and manipulate code programmatically. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer. |
| **YAML** | Yet Another Markup Language — human-readable data format used for Ansible inventories and configs. |
| **UID/GID** | User ID / Group ID — numeric identifiers that control file ownership on Linux. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as a lightweight alternative to systemd. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` or `dnf`). |
| **Hub-and-spoke** | Architecture where one central node (hub) pushes configuration outward to many managed nodes (spokes). |
| **`host_vars`** | Ansible mechanism where per-host variable files override inventory-level settings — a common source of silent misconfiguration. |
| **`--check --diff`** | Ansible dry-run flags: `--check` simulates changes without applying them; `--diff` shows what would change. |
| **`rsync -aHAX --numeric-ids`** | Archive-mode

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:04 AM EST.*
