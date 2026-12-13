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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: **`host_vars` files override inventory settings**. A stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently redirected playbooks to run on `ai-master` instead of the intended target. Always verify `ansible_connection` is SSH before running playbooks against sandbox nodes.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | Port `8080` reserved; ARM64 images only |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | No `systemd`; use `community.general.apk` |

### Flux-Resilient Playbook Standard

Never hardcode mutable hardware state — RAM size, DIMM count, GPU model, `/dev/sd*` paths, or NIC names like `enp9s0` — in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only.

### Scout & Surgeon Pipeline

The code-editing pipeline spans five stages across the cluster:

| Stage | Host | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116`) | AST/contract map via `POST /map` |
| Scout | `z170n` (`192.168.1.103`) | Minimal slice identification |
| Surgeon | `agx-orin` (`192.168.1.128`) | Search/replace hunk generation |
| Verify | `ai-master` → `orin-nano` | Syntax & contract validation |
| Approve | Web UI | Human gate before file mutation |

Verified diffs are staged to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json` and only applied after explicit user approval via `POST /api/approve-patch`.

## 3. Deployment & Wiring

### SSH & Connectivity

All Ansible connections use passwordless SSH with the key `/home/maynard/.ssh/id_ed25519_homelab`. When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Port Assignments & Gotchas

- **Port `8080` on `sandbox-pi`** is occupied by a `python3` service. Use `8088` (or higher) for sandbox container mappings.
- Docker port mappings follow `HOST:CONTAINER` syntax.
- Always run `ss -tulpn` before assigning sandbox ports.
- Verify HTTP endpoints from `ai-master` via `delegate_to: localhost` using `ansible.builtin.uri`.

### Running Playbooks

```bash
# Production dry-run
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/<playbook>.yml --check --diff

# Sandbox ping test (always verify before staging)
ansible -i ~/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### Migration Runbook Pattern (e.g., OtterWiki)

1. **Stop** the container on the source node (`docker-compose down`).
2. **Sync** data with `rsync -aHAX --numeric-ids` preserving UIDs/GIDs.
3. **Update** `hosts:` in the relevant playbook and upstream IPs in dependent services (e.g., Pi-hole DNS).
4. **Verify** with `--check --diff`, then apply and confirm the service loads correctly.

### Docker Module Usage

Use `community.docker.docker_container` (not `ansible.builtin.docker_container`, which does not exist). Ensure container images support `linux/arm64` when targeting Raspberry Pi nodes.

### Operational Guardrails

- Resolved tickets must be marked `"closed"` in `tickets.json` for accurate tracking.
- Large tool outputs are spooled and secrets are redacted before logging.
- The `iac_gate.py` script validates inventory changes before they propagate.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and targeted editing. |
| **Hub-and-spoke** | Architecture where one central node (hub) pushes configuration to all other nodes (spokes). |
| **IaC** | Infrastructure as Code — managing servers via declarative, version-controlled files rather than manual setup. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as a lightweight alternative to systemd. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer. |
| **`host_vars`** | Ansible variable files scoped to a single host; they override inventory-level settings and can silently redirect playbooks if misconfigured. |
| **`delegate_to`** | Ansible directive that runs a task on a different host than the current play target. |
| **`--check --diff`** | Ansible flags for dry-run mode: `--check` simulates changes, `--diff` shows what would change. |
| **Scout & Surgeon** | Multi-stage AI pipeline that maps code structure, identifies minimal edit targets, generates patches, and gates them behind human approval. |
| **Flux-resilient** | Design principle: never hardcode hardware-specific values that may change; keep configs declarative and role-based. |
| **`community.general.apk`** | Ansible module for managing packages on Alpine Linux via the `apk` package manager. |
| **`rsync -aHAX --numeric-ids`** | File sync command preserving

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:24 PM EST.*
