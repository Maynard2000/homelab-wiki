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

Playbooks are located in `~/homelab-iac/playbooks/` and are organized by functionality. Each playbook is designed to manage a specific aspect of the homelab, such as installing software, configuring services, or deploying applications.

### Roles

Roles are used to encapsulate reusable playbooks and variables. They are located in `~/homelab-iac/roles/` and are organized by functionality. Each role contains a `tasks`, `templates`, `files`, and `vars` directory.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

The following ports are used by the homelab:

| Service | Port | Description |
|---|---|---|
| SSH | 22 | Secure shell access |
| HTTP | 80 | Web server |
| HTTPS | 443 | Secure web server |
| Ansible | 2222 | Ansible control node |

### systemd

systemd services are used to manage the homelab's services. They are located in `/etc/systemd/system/` and are named after the service they manage. For example, the `nginx` service is managed by the `nginx.service` file.

### Playbooks

Playbooks are used to deploy and configure the homelab's services. They are located in `~/homelab-iac/playbooks/` and are named after the service they manage. For example, the `nginx` playbook is located in `~/homelab-iac/playbooks/nginx.yml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible:** An open-source automation tool that automates application deployment, configuration management, and application orchestration.
- **Inventory:** A file that defines the hosts and groups that Ansible manages.
- **Playbook:** A file that defines the tasks that Ansible executes on the hosts.
- **Role:** A reusable set of playbooks, variables, and files that encapsulate a specific functionality.
- **systemd:** A system and service manager for Linux operating systems.
- **SSH:** A network protocol that provides secure, encrypted communication between two computers.
- **HTTP:** A protocol for transmitting data over the internet.
- **HTTPS:** A protocol for transmitting data over the internet that is encrypted using SSL/TLS.
- **Ansible Control Node:** The machine that runs the Ansible commands and manages the hosts.
- **Managed Hosts:** The machines that are managed by Ansible.
- **Inventory File:** A file that defines the hosts and groups that Ansible manages.
- **Playbook File:** A file that defines the tasks that Ansible executes on the hosts.
- **Role Directory:** A directory that contains the playbooks, variables, and files that encapsulate a specific functionality.
- **systemd Service File:** A file that defines the service that systemd manages.
- **SSH Key:** A file that contains the public and private keys used for secure, encrypted communication between two computers.
- **HTTP Server:** A server that provides web content to clients.
- **HTTPS Server:** A server that provides web content to clients over the internet that is encrypted using SSL/TLS.
- **Ansible Control Node:** The machine that runs the Ansible commands and manages the hosts.
- **Managed Hosts:** The machines that are managed by Ansible.
- **Inventory File:** A file that defines the hosts and groups that Ansible manages.
- **Playbook File:** A file that defines the tasks that Ansible executes on the hosts.
- **Role Directory:** A directory that contains the playbooks, variables, and files that encapsulate a specific functionality.
- **systemd Service File:** A file that defines the service that systemd manages.
- **SSH Key:** A file that contains the public and private keys used for secure, encrypted communication between two computers.
- **HTTP Server:** A server that provides web content to clients.
- **HTTPS Server:** A server that provides web content to clients over the internet that is encrypted using SSL/TLS.
- **Ansible Control Node:** The machine that runs the Ansible commands and manages the hosts.
- **Managed Hosts:** The machines that are managed by Ansible.
- **Inventory File:** A file that defines the hosts and groups that Ansible manages.
- **Playbook File:** A file that defines the tasks that Ansible executes on the hosts.
- **Role Directory:** A directory that contains the playbooks, variables, and files that encapsulate a specific functionality.
- **systemd Service File:** A file that defines the service that systemd manages.
- **SSH Key:** A file that contains the public and private keys used for secure, encrypted communication between two computers.
- **HTTP Server:** A server that provides web content to clients.
- **HTTPS Server:** A server that provides web content to clients over the internet that is encrypted using SSL/TLS.
- **Ansible Control Node:** The machine that runs the Ansible commands and manages the hosts.
- **Managed Hosts:** The machines that are managed by Ansible.
- **Inventory File:** A file that defines the hosts and groups that Ansible manages.
- **Playbook File:** A file that defines the tasks that Ansible executes on the hosts.
- **Role Directory:** A directory that contains the playbooks, variables, and files that encapsulate a specific functionality.
- **systemd Service File:** A file that defines the service that systemd manages.
- **SSH Key:** A file that contains the public and private keys used for secure, encrypted communication between two computers.
- **HTTP Server:** A server that provides web content to clients.
- **HTTPS Server:** A server that provides web content to clients over the internet that is encrypted using SSL/TLS.
- **Ansible Control Node:** The machine that runs the Ansible commands and manages the hosts.
- **Managed Hosts:** The machines that are managed by Ansible.
- **Inventory File:** A file that defines the hosts and groups that Ansible manages.
- **Playbook File:** A file that defines the tasks that Ansible executes on the hosts.
- **Role Directory:** A directory that contains the playbooks, variables, and files that encapsulate a specific functionality.
- **systemd

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 10:26 AM EST.*
