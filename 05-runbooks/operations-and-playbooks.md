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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: **`host_vars` files override `hosts.yml` settings**. A stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently redirected playbooks to run on `ai-master` instead of the intended remote node. Always verify `ansible_connection` is `ssh` (never `local`) before running playbooks.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | Images must support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | Use `community.general.apk`, no systemd |

### Flux-Resilient Hardware Standard

A core guardrail: **never hardcode mutable hardware state** — RAM size, DIMM counts, GPU model, `/dev/sd*` or `/dev/nvme*` paths, or NIC names like `enp9s0`/`eth0` — in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only.

### Scout & Surgeon Pipeline

The 5-stage code-editing workflow spans three inference nodes:

| Stage | Node | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract map |
| Scout | `z170n` (`192.168.1.103:8080`) | Minimal slice ID |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Edit generation |

Verified diffs are staged to `~/lab-runner/.pending_tools/` and require explicit **Approve & Apply Patch** in the web UI before any file is modified.

## 3. Deployment & Wiring

### Ports & Network

- **Port `8080`** is reserved on `sandbox-pi` (`192.168.1.99`) by an existing `python3` service. Use `8088` or higher for sandbox container mappings.
- Docker port mappings follow `HOST:CONTAINER` syntax (e.g., `8088:80`).
- Always run `ss -tulpn` before assigning sandbox ports.
- HTTP endpoint verification is delegated to `localhost` (`ai-master`) via `delegate_to: localhost` to confirm end-to-end LAN reachability.

### SSH & Key Management

- The homelab SSH key is `/home/maynard/.ssh/id_ed25519_homelab`.
- Both sandbox nodes connect over passwordless SSH with passwordless `sudo`.
- When a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Playbook Execution Patterns

Dry-run a playbook before applying:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

Verify sandbox connectivity before any staging run:

```bash
ansible -i ~/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### Service Migration Runbook (OtterWiki Example)

1. **Stop** the container on the source node (`docker-compose down`).
2. **Sync** data with `rsync -aHAX --numeric-ids` preserving UIDs/GIDs.
3. **Update** `hosts:` in the playbook and upstream IP in dependent playbooks (e.g., `pihole.yml`).
4. **Verify** with `--check --diff`, then apply and confirm `http://wiki.home` loads correctly.

### Module Gotchas

- Use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist.
- On Alpine/OpenRC nodes, use `community.general.apk` for packages and `ansible.builtin.service` for service management.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Ansible** | An open-source automation tool that configures and deploys software across multiple servers over SSH using declarative YAML playbooks. |
| **AST** | Abstract Syntax Tree — a structured, tree-like representation of source code that tools can analyze without executing it. |
| **Hub-and-spoke** | A network architecture where one central node (the hub) manages and communicates with all other nodes (the spokes). |
| **OpenRC** | A lightweight init system used by Alpine Linux as an alternative to systemd. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution between machines. |
| **`host_vars`** | Ansible's per-host variable files; they take precedence over group-level or inventory-level settings, which is why stale overrides can silently redirect playbooks. |
| **`delegate_to`** | An Ansible keyword that runs a specific task on a different host than the one targeted by the play — used here to verify HTTP endpoints from `ai-master`. |
| **`--check --diff`** | Ansible flags for a dry run: `--check` simulates changes without applying them, and `--diff` shows what would change. |
| **Scout & Surgeon** | A custom multi-stage pipeline that maps code structure (AST), identifies minimal edit targets, generates search/replace patches, verifies them in a sandbox, and requires human approval before applying. |
| **Flux-resilient** | A design principle meaning configurations should tolerate hardware changes (new disks, different NICs, varying RAM) without breaking — achieved by never hard

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:18 AM EST.*
