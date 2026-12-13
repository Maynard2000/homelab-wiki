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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: **`host_vars` files override `hosts.yml` settings**. A stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently redirected playbooks to run on `ai-master` instead of the intended remote node. Always audit both `hosts.yml` and any `host_vars/` overrides before running playbooks.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | Images must support `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | No `systemd`; use `apk` + `ansible.builtin.service` |

### Flux-Resilient Hardware Standard

Never hardcode mutable hardware state — RAM size, DIMM count, GPU model, `/dev/sd*`/`/dev/nvme*` paths, or NIC names like `enp9s0`/`eth0` — in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only.

### Scout & Surgeon Pipeline

| Stage | Host | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract map |
| Scout | `z170n` (`192.168.1.103:8080`) | Minimal edit slices |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Search/replace hunks |
| Verify | `ai-master` → `orin-nano` | Syntax & contract check |
| Approve | Web UI | Human gate before apply |

The pipeline copies the repo into `/tmp/raphael_surgery_*`, applies whitespace-tolerant span matching, re-POSTs the patched tree to `orin-nano:8003/map`, and rejects any patch introducing a `PYTHON_SYNTAX_ERROR`. Verified diffs are written to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json`.

## 3. Deployment & Wiring

### Ports & Service Bindings

- **Port `8080` is reserved** on `sandbox-pi` (`192.168.1.99`) — a `python3` service already listens on `0.0.0.0:8080`. Use `8088` or higher for sandbox container mappings.
- Docker port mappings follow `HOST:CONTAINER` syntax. Always run `ss -tulpn` before assigning sandbox ports.
- HTTP endpoint verification is delegated to `localhost` (`ai-master`) via `delegate_to: localhost` using `ansible.builtin.uri` to confirm end-to-end LAN reachability.

### SSH & Known Hosts

- SSH key: `/home/maynard/.ssh/id_ed25519_homelab` (ed25519).
- If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.
- Both sandbox nodes connect over passwordless SSH with passwordless `sudo` and Docker access.

### Playbook Execution Patterns

```bash
# Dry-run with diff output
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/otterwiki.yml --check --diff

# Sandbox connectivity check
ansible -i ~/.hermes/inventories/sandbox/hosts.yml \
  sandbox -m ping
```

### Migration Runbook (OtterWiki Example)

1. Stop container: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify with `--check --diff`, then apply and confirm `http://wiki.home` loads correctly

### Module Gotchas

- Use `community.docker.docker_container` (not `ansible.builtin.docker_container`).
- Use `community.general.apk` for Alpine package management on `appliance-pi`.
- Always verify `ansible_connection` is `ssh` (never `local`) before running against remote nodes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used to analyze and manipulate code programmatically. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer. |
| **YAML** | Yet Another Markup Language — human-readable data serialization format used for Ansible inventories and configs. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as a lightweight alternative to systemd. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux. |
| **Hub-and-spoke** | Architecture where one central node (hub) controls and pushes configuration to all other nodes (spokes). |
| **`host_vars`** | Ansible mechanism for per-host variable overrides; takes precedence over group and inventory-level variables. |
| **`delegate_to`** | Ansible directive that runs a task on a different host than the one targeted by the play. |
| **`--check --diff`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:44 PM EST.*
