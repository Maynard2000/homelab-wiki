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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned is to always verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99`.

### Playbooks

Playbooks are stored in `~/homelab-iac/playbooks/` and are designed to handle various tasks such as installing software, configuring services, and deploying applications. Each playbook is associated with a specific inventory file.

### Roles

Roles are reusable components that encapsulate configuration and deployment logic. They are stored in `~/homelab-iac/roles/` and can be included in playbooks to simplify the management of complex configurations.

### Handlers

Handlers are tasks that are executed when a change occurs in a playbook. They are stored in `~/homelab-iac/handlers/` and are triggered by the `notify` keyword in playbooks.

## 3. Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **SSH:** 22
- **HTTP:** 80
- **HTTPS:** 443
- **Nginx:** 8080
- **Ansible:** 2222

### Systemd

Systemd services are managed using the `ansible.builtin.service` module. Playbooks in `~/homelab-iac/playbooks/` use this module to start, stop, and restart services.

### Playbooks

Playbooks are written in YAML and are located in `~/homelab-iac/playbooks/`. Each playbook is associated with a specific inventory file and is designed to handle a specific task.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible:** An open-source automation tool for configuration management, application deployment, and task automation.
- **Inventory:** A file that defines the hosts and groups that Ansible will manage.
- **Playbook:** A YAML file that defines a series of tasks to be executed on one or more hosts.
- **Role:** A reusable component that encapsulates configuration and deployment logic.
- **Handler:** A task that is executed when a change occurs in a playbook.
- **Systemd:** A system and service manager for Linux operating systems.
- **SSH:** A network protocol that provides secure remote login and other network services over an insecure network.
- **HTTP:** A protocol for transmitting data over the internet.
- **HTTPS:** A protocol for transmitting data over the internet using SSL/TLS encryption.
- **Nginx:** A high-performance web server and reverse proxy server.
- **Ansible:** An open-source automation tool for configuration management, application deployment, and task automation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:48 AM EST.*
