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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: **`host_vars` files override `hosts.yml` settings**. A stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` once caused playbooks to execute on `ai-master` instead of the intended remote node. Always verify `ansible_connection` is `ssh` (never `local`) before running playbooks against sandbox nodes.

### Node-Specific Constraints

| Node | OS / Init | Key Constraints |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | ARM64 images only; port `8080` reserved |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | `apk` + `community.general.apk`; no `systemd` |

### Flux-Resilient Hardware Standard

Never hardcode mutable hardware state — RAM size, DIMM count, GPU model, `/dev/sd*`/`/dev/nvme*` paths, or NIC names like `enp9s0`/`eth0` — in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only.

### Scout & Surgeon Pipeline

| Stage | Host | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116`) | AST/contract mapping |
| Scout | `z170n` (`192.168.1.103`) | Minimal slice identification |
| Surgeon | `agx-orin` (`192.168.1.128`) | Edit hunk generation |

Verified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json` and require explicit human approval via the web UI before any file is modified.

## 3. Deployment & Wiring

### Ports & Service Bindings

- **Port `8080`** on `sandbox-pi` (`192.168.1.99`) is occupied by an existing `python3` service. Use `8088:80` for container port mappings instead.
- Docker port mappings follow `HOST:CONTAINER` order.
- Always run `ss -tulpn` before assigning sandbox ports to avoid conflicts.

### SSH & Key Management

- The homelab SSH key is `/home/maynard/.ssh/id_ed25519_homelab`.
- Both sandbox nodes connect via passwordless SSH with passwordless `sudo`.
- If a host's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Playbook Execution Patterns

**Dry-run verification** (always run before applying):

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

**Sandbox connectivity check** (run before any staging playbook):

```bash
ansible -i ~/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

**HTTP endpoint verification** from `ai-master` using `delegate_to: localhost` to confirm LAN reachability after container deployment.

### Migration Runbook (OtterWiki Example)

1. Stop container on source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify with `--check --diff`, then apply and confirm `http://wiki.home` loads correctly

### Module Gotchas

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- On Alpine/OpenRC nodes, use `community.general.apk` for packages and `ansible.builtin.service` for service management.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files rather than manual setup. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer between machines. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as a lightweight alternative to systemd. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` or `dnf`). |
| **Hub-and-spoke** | A network topology where one central node (hub) manages and communicates with all other nodes (spokes). |
| **`host_vars`** | Ansible variable files scoped to a specific host; they take precedence over group-level or inventory-level variables. |
| **`--check --diff`** | Ansible flags for dry-run mode — `--check` simulates changes without applying them, `--diff` shows what would change. |
| **`delegate_to`** | Ansible keyword that runs a task on a different host than the one targeted by the play. |
| **Scout & Surgeon** | A multi-stage AI-assisted code editing pipeline that maps, scouts, and generates verified patches with human approval gates. |
| **`rsync -aHAX --numeric-ids`** | A file sync command preserving permissions, hard links, ACLs, extended attributes, and numeric UID/GID ownership. |
| **`ss -tulpn`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:44 PM EST.*
