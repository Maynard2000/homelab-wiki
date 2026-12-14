# Ansible Deployment & Operational Runbooks

## 1. Purpose & Architecture

The homelab utilizes **Ansible** as its primary configuration management and deployment engine. Playbooks are stored in `~/homelab-iac/playbooks/` and target a diverse fleet of ARM64 and x86 nodes, including Raspberry Pis and NVIDIA Jetson Orin modules. The architecture follows a **hub-and-spoke** model, with `ai-master` (`192.168.1.102`) serving as the Ansible control node, pushing playbooks over SSH to every managed host.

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

Playbooks are located in `~/homelab-iac/playbooks/` and are used to automate the deployment and configuration of various services and applications. Some key playbooks include:

- `deploy_ee_kanban_docker.yml`: Deploys Docker containers for the Kanban board.
- `deploy_ee_kanban_lint_and_log.yml`: Lints and logs the Kanban board application.
- `deploy_ee_kanban_sandbox.yml`: Deploys the sandbox environment.
- `deploy_ee_kanban_ssd.yml`: Deploys SSD-based storage solutions.
- `deploy_ee_kanban_sync_api.yml`: Synchronizes API services.
- `enable_sandbox_services.yml`: Enables services in the sandbox environment.
- `fix_sandbox_usb_quirk.yml`: Fixes USB quirks in the sandbox environment.
- `fix_ssd_systemd_mount.yml`: Fixes systemd mount issues on SSDs.
- `setup_sandbox_ssd.yml`: Sets up SSDs for the sandbox environment.

### Components

- **Ansible Control Node (`ai-master`):** The central node that runs Ansible playbooks.
- **Managed Nodes:** The nodes that are managed by Ansible, including production and sandbox nodes.
- **Inventory Files:** YAML files that define the managed nodes and their properties.
- **Playbooks:** YAML files that define the tasks to be executed on the managed nodes.
- **Roles:** Reusable sets of tasks and variables that can be included in playbooks.
- **Handlers:** Tasks that are triggered by other tasks when certain conditions are met.
- **Templates:** Jinja2 templates that can be used to generate configuration files.

## 3. Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **SSH:** 22 (default)
- **HTTP:** 80
- **HTTPS:** 443
- **Docker:** 2375 (TCP), 2376 (TLS)
- **Nginx:** 8080
- **Kanban Board:** 5000

### Systemd

Systemd services are used to manage the deployment and operation of various services on the managed nodes. Some key systemd services include:

- `docker.service`: Manages Docker containers.
- `nginx.service`: Manages the Nginx web server.
- `kanban-board.service`: Manages the Kanban board application.
- `ssd-storage.service`: Manages SSD-based storage solutions.

### Playbooks

Playbooks are used to automate the deployment and configuration of various services and applications. Some key playbooks include:

- `deploy_ee_kanban_docker.yml`: Deploys Docker containers for the Kanban board.
- `deploy_ee_kanban_lint_and_log.yml`: Lints and logs the Kanban board application.
- `deploy_ee_kanban_sandbox.yml`: Deploys the sandbox environment.
- `deploy_ee_kanban_ssd.yml`: Deploys SSD-based storage solutions.
- `deploy_ee_kanban_sync_api.yml`: Synchronizes API services.
- `enable_sandbox_services.yml`: Enables services in the sandbox environment.
- `fix_sandbox_usb_quirk.yml`: Fixes USB quirks in the sandbox environment.
- `fix_ssd_systemd_mount.yml`: Fixes systemd mount issues on SSDs.
- `setup_sandbox_ssd.yml`: Sets up SSDs for the sandbox environment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible:** An open-source automation tool that automates application deployment, configuration management, and application Orchestration.
- **Inventory:** A file that defines the managed nodes and their properties.
- **Playbook:** A file that defines the tasks to be executed on the managed nodes.
- **Role:** A reusable set of tasks and variables that can be included in playbooks.
- **Handler:** A task that is triggered by other tasks when certain conditions are met.
- **Template:** A Jinja2 template that can be used to generate configuration files.
- **Systemd:** A system and service manager for Linux operating systems.
- **SSH:** A network protocol that provides secure encrypted communication between two networked computers.
- **Docker:** An open-source platform that automates the deployment, scaling, and management of applications using containers.
- **Nginx:** An open-source web server and reverse proxy server.
- **Kanban Board:** A visual tool used to manage work items and track progress.
- **SSD:** A solid-state drive, a type of storage device that uses NAND flash memory to store data.
- **USB Quirk:** A hardware-specific issue that requires special handling.
- **Systemd Mount:** A systemd unit that mounts a filesystem.
- **Sandbox Environment:** A controlled environment used for testing and development.
- **Scout & Surgeon:** A pipeline that extends Ansible's reach into code editing, using a 3-tier execution model to map ASTs, scout minimal edit slices, and generate verified search/replace hunks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:31 PM EST.*
