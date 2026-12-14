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

Playbooks are stored in `~/homelab-iac/playbooks/` and are designed to handle various tasks such as installing software, configuring services, and deploying applications. Each playbook is associated with a specific role and is executed on the target nodes defined in the inventory files.

### Roles

Roles are reusable sets of tasks, variables, and files that encapsulate a specific functionality. Roles are stored in `~/homelab-iac/roles/` and are organized into directories with the following structure:

```
~/homelab-iac/roles/<role_name>/
├── tasks/
│   └── main.yml
├── handlers/
│   └── main.yml
├── files/
├── templates/
├── vars/
│   └── main.yml
└── defaults/
    └── main.yml
```

### Variables

Variables are used to store configuration values that can be reused across playbooks and roles. Variables are defined in the `vars/` directory of each role and can be overridden in the inventory files.

### Handlers

Handlers are tasks that are executed when a change occurs. Handlers are defined in the `handlers/` directory of each role and are triggered by the tasks that modify the system.

## 3. Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

Ansible uses SSH to communicate with the target nodes, so the SSH port (default is 22) must be open on all managed hosts. Additionally, some playbooks may require other ports to be open, such as ports for web servers or database services.

### Systemd

Systemd is used to manage services on the target nodes. Playbooks can use the `ansible.builtin.service` module to start, stop, and manage services. For example, to start the `nginx` service on all production nodes, the following playbook can be used:

```yaml
---
- name: Start Nginx Service
  hosts: production
  tasks:
    - name: Start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
```

### Playbooks

Playbooks are written in YAML and define the tasks to be executed on the target nodes. Playbooks are stored in `~/homelab-iac/playbooks/` and are associated with specific roles. Playbooks can be executed using the `ansible-playbook` command, specifying the inventory file and playbook file. For example, to run the `nginx` playbook on all production nodes, the following command can be used:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/nginx.yml
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible**: An open-source automation tool that simplifies IT infrastructure management.
- **Inventory**: A file that defines the target nodes and their properties.
- **Playbook**: A YAML file that defines the tasks to be executed on the target nodes.
- **Role**: A reusable set of tasks, variables, and files that encapsulate a specific functionality.
- **Variable**: A value that can be reused across playbooks and roles.
- **Handler**: A task that is executed when a change occurs.
- **SSH**: A network protocol that provides secure remote login and remote command execution.
- **Systemd**: A system and service manager for Linux operating systems.
- **Port**: A communication endpoint on a network device.
- **Deployment**: The process of installing and configuring software on a target system.

---
*Curated by Raphael from Git + RAG on 2026-12-13 09:30 PM EST.*
