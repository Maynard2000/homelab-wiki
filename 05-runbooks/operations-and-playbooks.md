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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: a stale `host_vars/sandbox-pi.yml` file with `ansible_connection: local` silently overrode the inventory and ran playbooks on `ai-master` instead of the remote Pi. Always verify connection mode before executing.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | Port `8080` reserved; use `8088` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | No `systemd`; use `community.general.apk` |

### Flux-Resilient Playbook Standard

Never hardcode mutable hardware state — RAM size, DIMM count, GPU model, `/dev/sd*`/`/dev/nvme*` paths, or NIC names like `enp9s0`/`eth0` — in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services; treat hardware discovery as a runtime concern.

### Scout & Surgeon Pipeline

| Stage | Host | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract map |
| Scout | `z170n` (`192.168.1.103:8080`) | Minimal slice ID |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Edit generation |

The pipeline copies the repo to `/tmp/raphael_surgery_*`, applies whitespace-tolerant span matching, re-verifies via the mapper, and writes unified diffs to `~/lab-runner/.pending_tools/`. Files are only modified after explicit **Approve & Apply Patch** in the web UI.

## 3. Deployment & Wiring

### SSH & Connectivity

All Ansible connections use SSH with the key `/home/maynard/.ssh/id_ed25519_homelab`. If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Port Assignments & Service Checks

- **`sandbox-pi` (`192.168.1.99`):** Port `8080` is occupied by a `python3` service. Use `8088:80` for container mappings. Always run `ss -tulpn` before assigning sandbox ports.
- **Docker modules:** Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` syntax.
- **HTTP verification:** Delegate `ansible.builtin.uri` checks to `localhost` (`ai-master`) to confirm end-to-end LAN reachability.

### Playbook Execution Patterns

```bash
# Verify sandbox connectivity before any playbook run
ansible -i ~/.hermes/inventories/sandbox/hosts.yml sandbox -m ping

# Dry-run production playbooks with diff output
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

### Migration Runbook (OtterWiki Example)

1. Stop container on source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify with `--check --diff`, apply, then confirm `http://wiki.home` loads correctly

### Ticket & State Management

Resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking. Large tool outputs are spooled and secrets are redacted before logging.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **YAML** | YAML Ain't Markup Language — human-readable data format used for Ansible inventories and configs |
| **OpenRC** | A dependency-based init system used by Alpine Linux as a lightweight alternative to systemd |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` or `dnf`) |
| **Hub-and-spoke** | Architecture where one central node (hub) pushes configuration to all remote nodes (spokes) |
| **Dry-run** | Executing a playbook with `--check` to preview changes without applying them |
| **Unified diff** | A text format showing line-level additions/removals between file versions |
| **Hot-reload** | Applying code changes to a running service without restarting it |
| **`host_vars`** | Ansible mechanism for per-host variable overrides; can silently override inventory settings |
| **`delegate_to`** | Ansible directive to run a task on a different host than the current play target |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:25 PM EST.*
