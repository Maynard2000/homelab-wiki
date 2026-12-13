# Ansible Deployment & Operational Runbooks

## 1. Purpose & Architecture

The homelab leverages **Ansible** as its primary configuration management and deployment engine. Playbooks are stored in `~/homelab-iac/playbooks/` and target a diverse fleet of ARM64 and x86 nodes, including Raspberry Pis and NVIDIA Jetson Orin modules. The architecture follows a **hub-and-spoke** model, with `ai-master` (`192.168.1.102`) serving as the Ansible control node, pushing playbooks over SSH to every managed host.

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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson is to always verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99`.

## 3. Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **SSH:** 22 (default)
- **HTTP/HTTPS:** 80, 443 (if applicable)
- **Ansible Control:** 22 (for SSH connections)

### Systemd Services

- **Production:** All services are managed by systemd.
- **Sandbox:** `appliance-pi` uses OpenRC instead of systemd.

### Playbooks

Playbooks are located in `~/homelab-iac/playbooks/`. Example playbooks include:

- `setup.yml`: Installs base system packages.
- `services.yml`: Manages systemd services.
- `docker.yml`: Deploys and manages Docker containers.

### Deployment Steps

1. **Prepare Inventory:**
   - Ensure the inventory files are correctly configured for the target nodes.

2. **Run Playbooks:**
   - Use the following command to run a playbook:
     ```bash
     ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/setup.yml
     ```

3. **Verify Deployment:**
   - Check the status of services and containers using:
     ```bash
     ansible -i ~/homelab-iac/inventory.ini all -m service --list
     ansible -i ~/homelab-iac/inventory.ini all -m docker_container --list
     ```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible:** An open-source automation tool for configuration management, application deployment, and task automation.
- **Inventory:** A file that defines the hosts and groups that Ansible manages.
- **Playbook:** A YAML file that contains a series of tasks to be executed on one or more hosts.
- **SSH:** A network protocol for secure remote login and command-line access to computer systems.
- **Systemd:** A system and service manager for Linux operating systems.
- **OpenRC:** A lightweight init system for Unix-like operating systems.
- **Docker:** A platform for developing, shipping, and running applications in containers.
- **AST:** Abstract Syntax Tree, a tree representation of the abstract syntactic structure of source code written in a programming language.
- **Qwen2.5-Coder-14B:** A language model used for code editing and analysis.
- **Qwen2.5-32B:** A language model used for code editing and analysis.

These terms and concepts are essential for understanding and managing the homelab's infrastructure and deployments.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:14 PM EST.*
