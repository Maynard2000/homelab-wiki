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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: **`host_vars` files override `hosts.yml` settings**. A stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently redirected playbooks to run on `ai-master` instead of the remote Pi. Always audit both levels before running playbooks.

### Node-Specific Constraints

| Node | OS / Init | Key Constraint |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Pi | Images must be `linux/arm64` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | No `systemd`; use `apk` + `ansible.builtin.service` |

### Flux-Resilient Hardware Standard

Never hardcode mutable hardware state — RAM size, DIMM count, GPU model, `/dev/sd*`/`/dev/nvme*` paths, or NIC names like `enp9s0`/`eth0` — in `profile_infra.yaml`, Ansible playbooks, or systemd units. Keep `profile_infra.yaml` declarative for roles and intended services only.

### Scout & Surgeon Pipeline

The code-editing pipeline runs across three inference nodes:

| Stage | Host | Role |
|---|---|---|
| Map | `orin-nano` (`192.168.1.116:8003`) | AST/contract mapping |
| Scout | `z170n` (`192.168.1.103:8080`) | Minimal slice identification |
| Surgeon | `agx-orin` (`192.168.1.128:8080`) | Edit hunk generation |

Verified diffs are staged to `~/lab-runner/.pending_tools/` and require explicit **Approve & Apply Patch** in the web UI before any file is modified.

## 3. Deployment & Wiring

### Ports & Service Bindings

- **Port `8080` is reserved** on `sandbox-pi` (`192.168.1.99`) by an existing `python3` service. Use `8088` or higher for sandbox container mappings.
- Docker port mappings follow `HOST:CONTAINER` syntax (e.g., `8088:80`).
- Always run `ss -tulpn` before assigning sandbox ports.
- HTTP endpoint verification is delegated to `localhost` (`ai-master`) via `delegate_to: localhost` using `ansible.builtin.uri`.

### SSH & Known Hosts

If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Playbook Execution Patterns

**Dry-run before apply:**
```bash
ansible-playbook -i ~/homelab-iac/inventory.ini \
  ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

**Sandbox connectivity check:**
```bash
ansible -i ~/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

**Docker module:** Use `community.docker.docker_container` (not `ansible.builtin.docker_container`, which is invalid).

### Migration Runbook (OtterWiki Example)

1. Stop container on source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `pihole.yml`
4. Verify with `--check --diff`, then apply and confirm `http://wiki.home` loads correctly

### Ticket Hygiene

All resolved tickets must be marked `"closed"` in `tickets.json` to maintain accurate status tracking.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — a structured representation of source code used for programmatic analysis and editing. |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution; the transport Ansible uses to reach nodes. |
| **hub-and-spoke** | Architecture where one control node (`ai-master`) pushes configuration outward to all managed hosts. |
| **OpenRC** | A lightweight init system used by Alpine Linux as a replacement for `systemd`. |
| **`host_vars`** | Per-host variable files in Ansible that take highest precedence, overriding group and play-level settings. |
| **`delegate_to`** | Ansible keyword that runs a task on a different host than the current play target (e.g., checking a remote service from `localhost`). |
| **`community.docker`** | The Ansible Galaxy collection providing Docker modules; replaces the nonexistent `ansible.builtin.docker_container`. |
| **Flux-resilient** | A design principle meaning configs must not break when hardware details (disk paths, NIC names, RAM) change. |
| **Scout & Surgeon** | A multi-stage AI pipeline that maps code structure, identifies minimal edits, generates patches, and gates them behind human approval. |
| **`--check --diff`** | Ansible flags for dry-run mode: `--check` simulates changes, `--diff` shows what would change without applying. |
| **`rsync -aHAX --numeric-ids`** | A file sync command preserving permissions, hard links, ACLs, extended attributes, and raw UID/GID numbers. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:44 AM EST.*
