# Ansible Deployment & Operational Runbooks

## 1. Purpose & Architecture

The homelab utilizes **Ansible** as its primary configuration management and deployment engine. All playbooks are stored in `~/homelab-iac/playbooks/` and target a diverse fleet of ARM64 and x86 nodes, including Raspberry Pis and NVIDIA Jetson Orin modules. The architecture follows a **hub-and-spoke** model, with `ai-master` (`192.168.1.102`) serving as the Ansible control node, pushing playbooks over SSH to every managed host.

Two deployment tiers are defined:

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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned:

## RAG Knowledge Hits

## Canonical Git Files
### LESSONS.md
# Homelab IaC & Sandbox Lessons Learned

> Persistent engineering log maintained by Raphael (`ai-master`) during container prototyping on `sandbox-pi` (`192.168.1.99`) and deployments to `appliance-pi` (`192.168.1.167`).

## Quick Reference Rules
- **`sandbox-pi` (`192.168.1.99`):** ARM64 Raspberry Pi. Always verify container images support `linux/arm64`.
- **`appliance-pi` (`192.168.1.167`):** Alpine Linux (`apk` + OpenRC, no `systemd`, busybox userland). Use `community.general.apk` and `ansible.builtin.service`.
- **Inventory:** Always verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99`.

---

## Log Entries

### 2026-11-30 — Initial Sandbox Inventory Fix
- **Target Node:** `sandbox-pi` (`192.168.1.99`)
- **Issue / Mistake:** `/home/maynard/.hermes/inventories/sandbox/hosts.yml` used play-level list syntax and `ansible_connection: local`, risking local execution on `ai-master` instead of SSH to `.99`.
- **Root Cause & Fix:** Converted inventory to standard YAML `all -> children -> sandbox / appliance` structure using SSH with `/home/maynard/.ssh/id_ed25519_homelab`.
- **Verified Working Pattern:** Always run `ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping` before running new staging playbooks.

### 2026-11-30 — Nginx Container Test & Reserved Port `8080` (`sandbox-pi`)
- **Target Node:** `sandbox-pi` (`192.168.1.99`)
- **Issue / Mistake:** Binding container port `80` to host port `8080` failed with `address already in use` on `sandbox-pi` because an existing `python3` service already listens on port `80`.
- **Root Cause & Fix:** Stopped the conflicting `python3` service and verified the Nginx container binds correctly.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **SSH:** 22
- **HTTP:** 80
- **HTTPS:** 443
- **Nginx:** 8080

### systemd Services

- **Nginx:** `nginx.service`
- **Python3:** `python3.service`

### Playbooks

- **Nginx Deployment:** `~/homelab-iac/playbooks/nginx.yml`
- **Python3 Setup:** `~/homelab-iac/playbooks/python3.yml`

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible:** An open-source automation tool for configuration management, application deployment, and task automation.
- **Inventory:** A file that defines the hosts and groups that Ansible manages.
- **Playbook:** A YAML file that defines a set of tasks to be executed on one or more hosts.
- **SSH:** A network protocol for secure remote login and other secure network services.
- **systemd:** A system and service manager for Linux operating systems.
- **AST:** Abstract Syntax Tree, a tree representation of the syntactic structure of source code.
- **Qwen2.5-Coder-14B:** A language model used for code editing and generation.
- **Qwen2.5-32B:** A language model used for code editing and generation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:32 AM EST.*
