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

The sandbox inventory uses standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connection via `/home/maynard/.ssh/id_ed25519_homelab`. A critical lesson learned is to always verify `ansible_connection` is SSH (never `local`) before running playbooks against `192.168.1.99`.

### Playbook Structure

Playbooks are stored in `~/homelab-iac/playbooks/` and are organized by functionality. Key playbooks include:

- `setup.yml`: Initializes new hosts.
- `nginx.yml`: Installs and configures Nginx.
- `docker.yml`: Installs and configures Docker.
- `otterwiki.yml`: Deploys and configures OtterWiki.

### Role Structure

Roles are stored in `~/homelab-iac/roles/` and are organized by functionality. Key roles include:

- `nginx`: Manages Nginx configuration.
- `docker`: Manages Docker installation and configuration.
- `otterwiki`: Manages OtterWiki installation and configuration.

## 3. Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **SSH**: 22
- **HTTP**: 80
- **HTTPS**: 443
- **Docker Registry**: 5000
- **Nginx Admin**: 8080

### Systemd Services

- `nginx.service`
- `docker.service`
- `otterwiki.service`

### Playbook Deployment

To deploy a playbook, use the following command:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/nginx.yml
```

To deploy to sandbox nodes, use:

```bash
ansible-playbook -i ~/.hermes/inventories/sandbox/hosts.yml ~/homelab-iac/playbooks/nginx.yml
```

### Example Playbook

Here is an example playbook for deploying Nginx:

```yaml
---
- name: Install and configure Nginx
  hosts: all
  become: yes
  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present

    - name: Ensure Nginx is running
      service:
        name: nginx
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible**: An open-source automation tool for configuration management, application deployment, and task automation.
- **Inventory**: A file that defines the hosts and groups that Ansible will manage.
- **Playbook**: A YAML file that defines a series of tasks to be executed on one or more hosts.
- **Role**: A reusable set of tasks, variables, and files that can be included in a playbook.
- **Systemd**: A system and service manager for Linux operating systems.
- **SSH**: A network protocol for secure remote login and command-line access to computer systems.
- **Docker**: An open-source platform for developing, shipping, and running applications in containers.
- **Nginx**: An open-source web server and reverse proxy server.
- **OtterWiki**: A simple, self-hosted wiki system.

By following these guidelines, homelab owners can efficiently manage and deploy their infrastructure using Ansible.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:32 PM EST.*
