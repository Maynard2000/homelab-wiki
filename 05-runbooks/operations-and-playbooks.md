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

### Playbooks & Components

- **Playbooks Directory:** `~/homelab-iac/playbooks/`
- **Inventory Files:**
  - `~/homelab-iac/inventory.ini` for production nodes.
  - `~/.hermes/inventories/sandbox/hosts.yml` for sandbox nodes.
- **Playbook Examples:**
  - `~/homelab-iac/playbooks/nginx.yml` for deploying Nginx.
  - `~/homelab-iac/playbooks/docker-compose.yml` for managing Docker Compose services.

### Components

- **Ansible Control Node:** `ai-master` (`192.168.1.102`)
- **Managed Nodes:** `sandbox-pi` (`192.168.1.99`), `appliance-pi` (`192.168.1.167`), and others.
- **Inventory Management:** YAML files for defining node groups and variables.
- **Playbook Execution:** Using `ansible-playbook` command with appropriate inventory files.

## 3. Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **SSH:** 22 (default)
- **HTTP/HTTPS:** 80, 443
- **Docker Registry:** 5000
- **Container Registry:** 5001

### Systemd Services

- **Nginx:** `nginx.service`
- **Docker:** `docker.service`
- **Docker Compose:** `docker-compose.service`

### Playbook Deployment

1. **Prepare Inventory:**
   ```bash
   ansible -i ~/homelab-iac/inventory.ini all -m ping
   ```

2. **Run Playbook:**
   ```bash
   ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/nginx.yml
   ```

3. **Check Playbook Execution:**
   ```bash
   ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/nginx.yml --check --diff
   ```

### Deployment Steps

1. **Stop Container:**
   ```bash
   docker-compose -f /opt/otterwiki/docker-compose.yml down
   ```

2. **Sync Data:**
   ```bash
   rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/
   ```

3. **Update Playbooks:**
   ```bash
   ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml --check --diff
   ```

4. **Verify & Clean Up:**
   ```bash
   # Verify deployment
   # Clean up old host
   ```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible:** An open-source automation tool for configuration management, application deployment, and task automation.
- **Inventory:** A file that defines the hosts and groups that Ansible manages.
- **Playbook:** A YAML file that contains a set of instructions for Ansible to execute.
- **SSH:** A network protocol that provides secure encrypted communication between two computers.
- **Systemd:** A system and service manager for Linux operating systems.
- **Docker:** An open-source platform for developing, shipping, and running applications in containers.
- **Docker Compose:** A tool for defining and running multi-container Docker applications.
- **Rsync:** A utility for efficiently transferring and synchronizing files between hosts.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:11 AM EST.*
