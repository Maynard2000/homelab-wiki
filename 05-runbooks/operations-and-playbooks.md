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

Playbooks are stored in `~/homelab-iac/playbooks/` and are executed using the `ansible-playbook` command. For example, to deploy a new service to production nodes, you would run:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/deploy_service.yml
```

For sandbox nodes, you would use:

```bash
ansible-playbook -i ~/.hermes/inventories/sandbox/hosts.yml ~/homelab-iac/playbooks/deploy_service.yml
```

### Systemd Services

Systemd services are managed using the `ansible.builtin.service` module. For example, to start and enable a service on production nodes, you would add the following task to your playbook:

```yaml
- name: Start and enable the service
  ansible.builtin.service:
    name: my_service
    state: started
    enabled: yes
```

For sandbox nodes, you would use the same task, but with the appropriate inventory file.

## 3. Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

Ports are managed using the `ansible.builtin.port` module. For example, to open port 8080 on production nodes, you would add the following task to your playbook:

```yaml
- name: Open port 8080
  ansible.builtin.port:
    port: 8080
    state: present
```

For sandbox nodes, you would use the same task, but with the appropriate inventory file.

### Systemd

Systemd services are managed using the `ansible.builtin.service` module. For example, to start and enable a service on production nodes, you would add the following task to your playbook:

```yaml
- name: Start and enable the service
  ansible.builtin.service:
    name: my_service
    state: started
    enabled: yes
```

For sandbox nodes, you would use the same task, but with the appropriate inventory file.

### Playbooks

Playbooks are stored in `~/homelab-iac/playbooks/` and are executed using the `ansible-playbook` command. For example, to deploy a new service to production nodes, you would run:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/deploy_service.yml
```

For sandbox nodes, you would use:

```bash
ansible-playbook -i ~/.hermes/inventories/sandbox/hosts.yml ~/homelab-iac/playbooks/deploy_service.yml
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible**: An open-source automation tool for configuration management, application deployment, and task automation.
- **Inventory**: A file that defines the hosts and groups that Ansible will manage.
- **Playbook**: A YAML file that contains a series of tasks to be executed on one or more hosts.
- **Systemd**: A system and service manager for Linux operating systems.
- **SSH**: A network protocol that provides secure, encrypted communication between two computers.
- **Inventory Structure**: A hierarchical structure that defines the hosts and groups that Ansible will manage.
- **Playbooks**: A series of tasks to be executed on one or more hosts.
- **Systemd Services**: Services managed by the systemd system and service manager.
- **Ports**: Network ports that are used to communicate between different applications and services.
- **Inventory File**: A file that defines the hosts and groups that Ansible will manage.
- **Playbook Execution**: The process of running a playbook to execute a series of tasks on one or more hosts.
- **Systemd Service Management**: The process of starting, stopping, and enabling services managed by the systemd system and service manager.
- **Port Management**: The process of opening, closing, and managing network ports used to communicate between different applications and services.
- **Inventory Structure**: A hierarchical structure that defines the hosts and groups that Ansible will manage.
- **Playbooks**: A series of tasks to be executed on one or more hosts.
- **Systemd Services**: Services managed by the systemd system and service manager.
- **Ports**: Network ports that are used to communicate between different applications and services.
- **Inventory File**: A file that defines the hosts and groups that Ansible will manage.
- **Playbook Execution**: The process of running a playbook to execute a series of tasks on one or more hosts.
- **Systemd Service Management**: The process of starting, stopping, and enabling services managed by the systemd system and service manager.
- **Port Management**: The process of opening, closing, and managing network ports used to communicate between different applications and services.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:36 PM EST.*
