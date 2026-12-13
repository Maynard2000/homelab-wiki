# Ansible Deployment & Operational Runbooks

## 1. Purpose & Architecture

The homelab leverages **Ansible** as its primary configuration management and deployment engine. All playbooks are stored in `~/homelab-iac/playbooks/` and target a diverse fleet of ARM64 and x86 nodes, including Raspberry Pis and NVIDIA Jetson Orin modules. The architecture follows a **hub-and-spoke** model, with `ai-master` (`192.168.1.102`) serving as the Ansible control node, pushing playbooks over SSH to every managed host.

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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned is to always verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99`.

### Playbooks

Playbooks are stored in `~/homelab-iac/playbooks/` and are organized by functionality. Key playbooks include:

- `setup.yml` — Initial setup of new nodes.
- `services.yml` — Deployment and management of systemd services.
- `docker.yml` — Deployment and management of Docker containers.
- `networking.yml` — Configuration of network settings.

### Roles

Roles are used to encapsulate reusable playbooks and variables. Key roles include:

- `common` — Common configurations across all nodes.
- `services` — Role for deploying and managing services.
- `docker` — Role for deploying and managing Docker containers.
- `network` — Role for configuring network settings.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **SSH:** 22 (default)
- **HTTP:** 80
- **HTTPS:** 443
- **Docker Registry:** 5000

### systemd

Systemd services are managed through the `services.yml` playbook. Key services include:

- `nginx` — Web server.
- `docker` — Container runtime.
- `pihole` — DNS sinkhole.

### Playbooks

Playbooks are executed using the `ansible-playbook` command. Key commands include:

- `ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/setup.yml` — Initial setup of new nodes.
- `ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/services.yml` — Deployment and management of systemd services.
- `ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/docker.yml` — Deployment and management of Docker containers.
- `ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/networking.yml` — Configuration of network settings.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible:** Open-source automation tool for configuration management, application deployment, and task automation.
- **Inventory:** File that defines the list of managed hosts and their variables.
- **Playbook:** YAML file that contains a series of tasks to be executed on managed hosts.
- **Role:** Encapsulated set of tasks, variables, and files that can be reused across multiple playbooks.
- **Systemd:** System and service manager for Linux operating systems.
- **SSH:** Secure Shell protocol for secure remote login and command execution.
- **Docker:** Platform for developing, shipping, and running applications in containers.
- **HTTP:** Hypertext Transfer Protocol for transmitting data over the web.
- **HTTPS:** Secure version of HTTP that encrypts data transmitted between the client and server.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:50 PM EST.*
