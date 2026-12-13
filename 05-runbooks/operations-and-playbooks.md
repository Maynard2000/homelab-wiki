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

### Flux-Resilient Hardware Standard

Never hardcode mutable hardware state — RAM size, DIMM count, GPU model, `/dev/sd*`/`/dev/nvme*` paths, or NIC names like `enp9s0`/`eth0` — in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only.

### Scout & Surgeon Pipeline

The code-editing pipeline spans five stages across three nodes:

| Stage | Node | Role |
|---|---|---|
| 1 — Map | `orin-nano` (`192.168.1.116`) | AST/contract map via `POST /map` |
| 2 — Scout | `z170n` (`192.168.1.103`) | Minimal slice identification |
| 3 — Surgeon | `agx-orin` (`192.168.1.128`) | Search/replace hunk generation |
| 4 — Verify | `ai-master` → `orin-nano` | Syntax check, diff staging |
| 5 — Approve | Web UI | Human gate before file write |

Verified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`. Live files are only modified after explicit user approval via `POST /api/approve-patch`, followed by automatic `reload_registry()` hot-reloading.

## 3. Deployment & Wiring

### SSH & Connectivity

All Ansible connections use SSH with the key `/home/maynard/.ssh/id_ed25519_homelab`. If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Pre-Flight Checks

Before running any playbook against sandbox nodes:

```bash
ansible -i ~/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH connectivity and that `ansible_connection` resolves to `ssh` (not `local`).

### Port Management

On `sandbox-pi`, port `8080` is occupied by a `python3` service. Always run `ss -tulpn` before assigning sandbox container ports. The verified staging port for HTTP services is `8088:80`. Use `community.docker.docker_container` (not `ansible.builtin.docker_container`) and verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### Playbook Patterns

For service migrations (e.g., OtterWiki), the standard runbook is:

1. **Stop** the container on the source node (`docker-compose down`).
2. **Sync** data with `rsync -aHAX --numeric-ids` to preserve UIDs/GIDs.
3. **Update** `hosts:` in the relevant playbook and upstream IPs in dependent configs (e.g., PiHole DNS).
4. **Dry-run** with `ansible-playbook --check --diff` before applying.
5. **Verify** the service loads correctly, then clean up the old host.

### Docker Module Usage

Always use `community.docker.docker_container` — the `ansible.builtin.docker_container` module does not exist. Port mappings follow `HOST:CONTAINER` syntax.

### Operational Guardrails

- Resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking.
- Large tool outputs are spooled to disk with secret redaction to prevent credential leakage in logs.
- All resolved deployment issues are logged in `docs/LESSONS.md` with target node, root cause, fix, and verified working pattern.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | Open-source configuration management tool that automates provisioning and deployment over SSH using declarative YAML playbooks. |
| **AST** | Abstract Syntax Tree — a structured representation of source code used by the Scout & Surgeon pipeline to understand and edit files safely. |
| **Hub-and-Spoke** | Architecture where one central node (`ai-master`) controls and pushes configuration to all other nodes. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as a lightweight alternative to systemd. |
| **PiHole** | Network-level ad blocker that acts as a DNS sinkhole; its upstream IP must be updated when service hosts migrate. |
| **RAG** | Retrieval-Augmented Generation — a technique combining document retrieval with LLM generation, used in the wiki planning tool. |
| **rsync** | A file synchronization tool that efficiently transfers and syncs files between hosts, preserving permissions and attributes. |
| **Scout & Surgeon** | A multi-stage AI pipeline that maps code structure, identifies minimal edit targets, generates patches, and gates them behind human approval. |
| **SSH** | Secure Shell — the encrypted protocol used for all remote node communication and Ansible task execution. |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:24 AM EST.*
