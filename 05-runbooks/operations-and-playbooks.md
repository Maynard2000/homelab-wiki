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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: **`host_vars` files override `hosts.yml` settings**. A stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently redirected playbooks to run on `ai-master` instead of the remote Pi. Always audit both `hosts.yml` and any `host_vars/` overrides before running playbooks.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | ARM64 images only; port `8080` taken |
| `appliance-pi` (`192.168.1.167`) | Alpine/OpenRC | No `systemd`; use `apk` + `service` |

### Flux-Resilient Playbook Standard

Never hardcode mutable hardware state — RAM size, DIMM counts, GPU model, `/dev/sd*`/`/dev/nvme*` paths, or NIC names like `enp9s0`/`eth0` — in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only.

### Known Port Conflicts

`sandbox-pi` (`192.168.1.99`) has a `python3` service bound to `0.0.0.0:8080`. Always run `ss -tulpn` before assigning sandbox container ports. The verified workaround is port `8088:80`.

## 3. Deployment & Wiring

### Running Playbooks

```bash
# Production (dry-run check)
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/<playbook>.yml --check --diff

# Sandbox connectivity test
ansible -i ~/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### SSH Key Management

If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Container Module Usage

Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` syntax. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost` using `ansible.builtin.uri`.

### Migration Runbook Pattern (OtterWiki Example)

1. Stop container: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify with `--check --diff`, then apply and confirm `http://wiki.home` loads

### Scout & Surgeon Pipeline

| Stage | Host | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract map |
| Scout | `z170n` (`192.168.1.103:8080`) | Minimal edit slices |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Verified hunks |
| Verify | `ai-master` → `orin-nano` | Syntax/contract check |
| Approve | Web UI | Human gate before apply |

Patches are staged to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json` and only applied after explicit user approval via `POST /api/approve-patch`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used to understand and manipulate files programmatically. |
| **IaC** | Infrastructure as Code — managing servers via declarative config files instead of manual setup. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution. |
| **YAML** | Yet Another Markup Language — human-readable config format used in Ansible inventories. |
| **ARM64** | 64-bit ARM processor architecture (used by Raspberry Pi 4/5, Jetson). |
| **OpenRC** | A lightweight init system used by Alpine Linux instead of systemd. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux. |
| **Hub-and-spoke** | Architecture where one central node (hub) controls and pushes config to all others (spokes). |
| **`host_vars`** | Ansible mechanism where per-host variable files override inventory-level settings. |
| **`delegate_to`** | Ansible directive to run a task on a different host than the current play target. |
| **`--check --diff`** | Ansible flags for dry-run mode that shows what *would* change without making changes. |
| **rsync** | Remote sync tool that copies files while preserving permissions, ownership, and structure. |
| **`ss -tulpn`** | Command to list all listening sockets, showing which ports are already in use. |
| **Scout & Surgeon** | Multi-stage AI pipeline that maps code, identifies minimal edits, generates patches, and requires human approval before applying. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:05 PM EST.*
