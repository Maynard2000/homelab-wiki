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

Playbooks are stored in `~/homelab-iac/playbooks/` and are designed to automate the deployment and configuration of various services across the homelab. Each playbook is tailored to the specific needs of the target node, ensuring that the correct services and configurations are applied.

### Roles

Roles are used to organize playbooks and make them reusable. Each role contains a set of tasks, handlers, and templates that are used to configure a specific service or application. Roles are stored in `~/homelab-iac/roles/` and are referenced in playbooks using the `include_role` module.

### Handlers

Handlers are used to ensure that certain tasks are only executed when a change occurs. For example, a handler might be used to restart a service when a configuration file is updated. Handlers are defined in the `handlers` section of a playbook and are triggered by tasks that modify the state of the system.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

Each node in the homelab has a set of ports that are used to communicate with other nodes and services. The most common ports used are:

- **22** — SSH for remote access.
- **80** — HTTP for web services.
- **443** — HTTPS for secure web services.
- **2222** — SSH for the sandbox nodes.

### systemd

systemd is used to manage services on each node in the homelab. Each service is defined in a separate unit file, which is stored in `/etc/systemd/system/`. The unit files are referenced in playbooks using the `systemd` module.

### Playbooks

Playbooks are used to deploy and configure services on each node in the homelab. Playbooks are written in YAML and are stored in `~/homelab-iac/playbooks/`. Each playbook is designed to automate the deployment and configuration of a specific service or application.

### Deployment Process

The deployment process is automated using Ansible. The following steps are typically followed:

1. **Inventory** — The inventory file is used to define the nodes that will be managed by Ansible. The inventory file is stored in `~/homelab-iac/inventory.ini` and is referenced in playbooks using the `-i` option.
2. **Playbook** — The playbook is used to deploy and configure services on each node. The playbook is stored in `~/homelab-iac/playbooks/` and is referenced using the `-m` option.
3. **Role** — The role is used to organize playbooks and make them reusable. The role is stored in `~/homelab-iac/roles/` and is referenced in playbooks using the `include_role` module.
4. **Handler** — The handler is used to ensure that certain tasks are only executed when a change occurs. The handler is defined in the `handlers` section of a playbook and is triggered by tasks that modify the state of the system.
5. **Deployment** — The deployment process is automated using Ansible. The deployment process is triggered by running the `ansible-playbook` command with the appropriate options.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible** — An open-source automation tool that simplifies IT infrastructure management.
- **Inventory** — A file that defines the nodes that will be managed by Ansible.
- **Playbook** — A file that defines the tasks that will be executed on each node.
- **Role** — A reusable set of tasks, handlers, and templates that are used to configure a specific service or application.
- **Handler** — A task that is only executed when a change occurs.
- **systemd** — A system and service manager for Linux operating systems.
- **SSH** — A network protocol that provides secure remote access to a computer system.
- **HTTP** — A protocol for transmitting data over the internet.
- **HTTPS** — A protocol for transmitting data over the internet using SSL/TLS encryption.
- **TCP/IP** — A set of communication protocols that enable devices to communicate over a network.
- **IP Address** — A unique identifier for a device on a network.
- **Port** — A communication endpoint on a device that is used to send and receive data.
- **Firewall** — A network security system that controls incoming and outgoing network traffic.
- **Network** — A collection of devices that are connected together and can communicate with each other.
- **Router** — A device that forwards data packets between different networks.
- **Switch** — A device that forwards data packets between devices on the same network.
- **Firewall** — A network security system that controls incoming and outgoing network traffic.
- **VPN** — A virtual private network that provides a secure and encrypted connection between two or more devices.
- **SSH** — A network protocol that provides secure remote access to a computer system.
- **HTTP** — A protocol for transmitting data over the internet.
- **HTTPS** — A protocol for transmitting data over the internet using SSL/TLS encryption.
- **TCP/IP** — A set of communication protocols that enable devices to communicate over a network.
- **IP Address** — A unique identifier for a device on a network.
- **Port** — A communication endpoint on a device that is used to send and receive data.
- **Firewall** — A network security system that controls incoming and outgoing network traffic.
- **Network** — A collection of devices that are connected together and can communicate with each other.
- **Router** — A device that forwards data packets between different networks.
- **Switch** — A device that forwards data packets between devices on the same network.
- **Firewall** — A network security system that controls incoming and outgoing network traffic.
- **VPN** — A virtual private network that provides a secure and encrypted connection between two or more devices.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 11:06 AM EST.*
