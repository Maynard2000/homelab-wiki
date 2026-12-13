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

### Playbook Structure

Playbooks are stored in `~/homelab-iac/playbooks/` and are organized by functionality. Key playbooks include:

- `base.yml` — Base configuration for all nodes.
- `production.yml` — Production-specific configurations.
- `sandbox.yml` — Sandbox-specific configurations.
- `services.yml` — Deployment of services like Nginx, PostgreSQL, etc.

### Role Structure

Roles are stored in `~/homelab-iac/roles/` and are organized by functionality. Key roles include:

- `common` — Common configurations for all nodes.
- `production` — Production-specific configurations.
- `sandbox` — Sandbox-specific configurations.
- `services` — Deployment of services like Nginx, PostgreSQL, etc.

## 3. Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **SSH** (`22`) — Used for Ansible control and management.
- **HTTP/HTTPS** (`80`, `443`) — Used for web services.
- **Nginx** (`8080`) — Used for reverse proxying.
- **PostgreSQL** (`5432`) — Used for database services.

### Systemd Services

- **Nginx** — `nginx.service`
- **PostgreSQL** — `postgresql.service`

### Playbook Deployment

To deploy a playbook, use the following command:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/production.yml
```

To deploy a sandbox playbook, use the following command:

```bash
ansible-playbook -i ~/.hermes/inventories/sandbox/hosts.yml ~/homelab-iac/playbooks/sandbox.yml
```

### Example Playbook

Here is an example playbook for deploying Nginx:

```yaml
---
- name: Deploy Nginx
  hosts: all
  become: yes
  roles:
    - common
    - production
    - services
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible** — An open-source automation tool for configuration management, application deployment, and task automation.
- **Inventory** — A list of managed hosts and their associated variables.
- **Playbook** — A YAML file that defines a set of tasks to be executed on one or more hosts.
- **Role** — A set of tasks, variables, and files that can be reused across multiple playbooks.
- **Systemd** — A system and service manager for Linux operating systems.
- **SSH** — A network protocol for secure remote login and command-line access to computer systems.
- **Nginx** — An open-source web server and reverse proxy server.
- **PostgreSQL** — An open-source object-relational database system.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:09 PM EST.*
