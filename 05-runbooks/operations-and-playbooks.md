# Ansible Deployment & Operational Runbooks

## 1. Purpose & Architecture

The homelab uses **Ansible** as its primary configuration management and deployment engine. All playbooks live under `~/homelab-iac/playbooks/` and target a heterogeneous fleet of ARM64 and x86 nodes — from Raspberry Pis to NVIDIA Jetson Orin modules. The architecture follows a **hub-and-spoke** model: `ai-master` (`192.168.1.102`) acts as the Ansible control node, pushing playbooks over SSH to every managed host.

Two distinct deployment tiers exist:

- **Production nodes** — managed via `~/homelab-iac/inventory.ini` with full systemd-based services.
- **Sandbox nodes** — `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) use a separate inventory at `~/.hermes/inventories/sandbox/hosts.yml` with stricter constraints (ARM64-only images, Alpine/OpenRC on appliance-pi).

A persistent engineering log (`docs/LESSONS.md`) records every deployment mistake and verified fix, creating an institutional memory that prevents repeat failures.

The **Scout & Surgeon** pipeline (`tools/scout_and_surgery.py`) extends Ansible's reach into code editing. It uses a 3-tier execution model across `orin-nano`, `z170n`, and `agx-orin` to map ASTs, scout minimal edit slices, and generate verified search/replace hunks — all gated behind human approval before any file is touched.

## 2. Configuration & Components

### Inventory Structure

| Inventory | Path | Target Nodes |
|---|---|---|
| Production | `~/homelab-iac/inventory.ini` | All homelab hosts |
| Sandbox | `~/.hermes/inventories/sandbox/hosts.yml` | `.99`, `.167` |

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned: **`host_vars` files override `hosts.yml` settings** — a stale `host_vars/sandbox-pi.yml` with `ansible_connection: local` once caused playbooks to execute on `ai-master` instead of the intended target.

### Key Playbooks

| Playbook | Purpose |
|---|---|
| `deploy-orin-rag.yml` | Deploy RAG stack to Orin nodes |
| `tune-agx-architect.yml` | Architecture tuning for AGX |
| `sandbox-immutable.yml` | Immutable sandbox provisioning |
| `rename-pxe-worker.yml` | PXE worker renaming |
| `curate-raphael-refs.yml` | Reference curation |
| `deploy_raphael_harvester.yml` | Harvester service deploy |
| `deploy_raphael_tts_alpine.yml` | TTS on Alpine nodes |
| `migrate-raphael-voice.yml` | Voice service migration |
| `otterwiki.yml` | OtterWiki container deploy |

### Flux-Resilient Hardware Rules

Never hardcode mutable hardware state in `profile_infra.yaml`, playbooks, or systemd units. This includes RAM size, DIMM count, GPU model, `/dev/sd*`/`/dev/nvme*` paths, and NIC names like `enp9s0` or `eth0`. Keep `profile_infra.yaml` declarative for roles and intended services only.

### Node-Specific Constraints

| Node | OS / Init | Package Mgr |
|---|---|---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Linux | `apt` |
| `appliance-pi` (`192.168.1.167`) | Alpine / OpenRC | `apk` |

On `appliance-pi`, use `community.general.apk` and `ansible.builtin.service` — **no systemd exists**. Always verify container images support `linux/arm64` before deploying to sandbox nodes.

## 3. Deployment & Wiring

### Pre-Flight Checks

Before any playbook execution:

1. **Ping test:** `ansible -i <inventory> <group> -m ping` — confirms SSH connectivity.
2. **Port audit:** Run `ss -tulpn` on the target to identify occupied ports. Port `8080` is reserved on `sandbox-pi` by an existing `python3` service.
3. **Connection verification:** Confirm `ansible_connection` is `SSH`, never `local`, when targeting remote nodes.

### Docker Container Deployments

Use `community.docker.docker_container` (not `ansible.builtin.docker_container`). Port mappings follow `HOST:CONTAINER` syntax. For sandbox staging, use port `8088:80` to avoid conflicts. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost` using `ansible.builtin.uri`.

### Service Migration Runbook (OtterWiki Example)

1. Stop container: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. Sync data: `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/`
3. Update `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and upstream IP in `pihole.yml`
4. Dry-run: `ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml --check --diff`
5. Apply and verify `http://wiki.home` loads correctly

### SSH Key Management

If a node's IP changes, run `ssh-keygen -f ~/.ssh/known_hosts -R <ip>` on `ai-master`, verify via `discover_nodes` (updating `inventory.json`), and commit with `git_sync`.

### Scout & Surgeon Pipeline Ports

| Stage | Host | Port |
|---|---|---|
| Map (AST) | `orin-nano` (`192.168.1.116`) | `8003` |
| Scout (14B) | `z170n` (`192.168.1.103`) | `8080` |
| Surgeon (32B) | `agx-orin` (`192.168.1.128`) | `8080` |

Patches are staged to `~/lab-runner/.pending_tools/patch_<repo>_<timestamp>.json` and require explicit **Approve & Apply Patch** via the web UI before modifying live files.

### Operational Runbook SOP

The service bringup SOP (`docs/runbooks/service-bringup-sop.md`) standardizes new service deployment: define role in `profile_infra.yaml`, write playbook, test in sandbox, verify SSH ping, deploy to production, confirm endpoint health.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AST** | Abstract Syntax Tree — structured representation of source code used for programmatic analysis and editing |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files |
| **PXE** | Preboot Execution Environment — network-based boot protocol for provisioning machines without local storage |
| **RAG** | Retrieval-Augmented Generation — AI pattern combining document retrieval with language model generation |
| **SOP** | Standard Operating Procedure — documented step-by-step process for repeatable tasks |
| **TTS** | Text-to-Speech — service converting written text into spoken audio |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **VLAN** | Virtual Local Area Network — logical network segmentation over physical infrastructure |
| **Flux-resilient** | Design principle: configurations must survive hardware changes without manual edits |
| **Hub-and

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:04 PM EST.*
