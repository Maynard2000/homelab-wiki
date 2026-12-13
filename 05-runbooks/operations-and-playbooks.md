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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: **`host_vars` files override `hosts.yml` settings**. A stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently redirected playbooks to run on `ai-master` instead of the intended remote node. Always verify `ansible_connection` is `ssh` (never `local`) before running playbooks against sandbox nodes.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | Images must support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | No `systemd`; use `apk` + `community.general.apk` |

### Flux-Resilient Playbook Standard

A core guardrail: **never hardcode mutable hardware state** — RAM size, DIMM count, GPU model, `/dev/sd*`/`/dev/nvme*` paths, or NIC names like `enp9s0`/`eth0` — in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only.

### Scout & Surgeon Pipeline

The code-editing pipeline spans five stages across three nodes:

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract mapping |
| Scout | `z170n` (`192.168.1.103:8080`) | Minimal slice identification |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Edit hunk generation |

Verification runs on `ai-master`, copying the repo to `/tmp/raphael_surgery_*`, applying edits with whitespace-tolerant span matching, and re-posting to `orin-nano` for syntax/contract validation. Verified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json` and require explicit human approval via the web UI before any file is modified.

## 3. Deployment & Wiring

### Ports & Network

- **Port `8080` is reserved** on `sandbox-pi` (`192.168.1.99`) by an existing `python3` service. Use `8088` or higher for sandbox container bindings.
- Docker port mappings follow `HOST:CONTAINER` syntax (e.g., `8088:80`).
- Always run `ss -tulpn` before assigning sandbox ports to avoid conflicts.
- HTTP endpoint verification is delegated to `localhost` (`ai-master`) via `delegate_to: localhost` using `ansible.builtin.uri`.

### SSH & Known Hosts

When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, then verify connectivity via `discover_nodes` (which updates `inventory.json`), and commit with `git_sync`.

### Playbook Execution Patterns

**Dry-run verification** is mandatory before applying changes:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

**Sandbox connectivity test** before any staging playbook:

```bash
ansible -i ~/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### Container Module Usage

Use `community.docker.docker_container` (not `ansible.builtin.docker_container`, which is invalid). For Alpine-based `appliance-pi`, use `community.general.apk` for package management and `ansible.builtin.service` for OpenRC service control.

### Migration Runbook Pattern

Service migrations (e.g., OtterWiki) follow a four-step pattern:

1. **Stop** the container on the source node (`docker-compose down`).
2. **Sync** data with `rsync -aHAX --numeric-ids` to preserve UIDs/GIDs.
3. **Update** Ansible playbooks — change `hosts:` in the service playbook and upstream IP in dependent playbooks (e.g., Pi-hole DNS).
4. **Verify** the service loads correctly, then clean up the old host.

### Ticket Lifecycle

Resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking. This is enforced as a guardrail in the lab-runner tooling.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for analysis and targeted editing |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **YAML** | YAML Ain't Markup Language — human-readable data serialization format used in Ansible inventories and playbooks |
| **AST Map** | A compact Markdown summary of a codebase's structure, returned by the mapper service on `orin-nano` |
| **Hub-and-Spoke** | Architecture where one central node (`ai-master`) controls and pushes configuration to all other nodes |
| **OpenRC** | A dependency-based init system used by Alpine Linux as a lightweight alternative to `systemd` |
| **`host_vars`** | Ansible variable files scoped to a specific host; they take precedence over inventory-level settings |
| **`delegate_to`** | Ansible directive that runs a task on a different host than the current play target |
| **`--check --diff`** | Ansible flags for dry-run mode: `--check` simulates changes, `--diff` shows what

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:38 AM EST.*
