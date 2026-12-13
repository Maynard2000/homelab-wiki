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

Playbooks are stored in `~/homelab-iac/playbooks/` and are organized by functionality. Key playbooks include:

- `otterwiki.yml` — Deploys and configures OtterWiki.
- `pihole.yml` — Installs and configures Pi-hole.
- `home-assistant.yml` — Deploys and configures Home Assistant.

### Roles

Roles are stored in `~/homelab-iac/roles/` and are organized by functionality. Key roles include:

- `otterwiki` — Manages OtterWiki installation and configuration.
- `pihole` — Manages Pi-hole installation and configuration.
- `home-assistant` — Manages Home Assistant installation and configuration.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **SSH:** 22 (default)
- **HTTP:** 80
- **HTTPS:** 443
- **Nginx:** 8080

### systemd

Systemd services are managed in `~/homelab-iac/roles/<role_name>/tasks/main.yml`. Key services include:

- `otterwiki.service` — Manages OtterWiki service.
- `pihole.service` — Manages Pi-hole service.
- `home-assistant.service` — Manages Home Assistant service.

### Playbooks

Playbooks are executed using `ansible-playbook` with the appropriate inventory file. Key commands include:

- `ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml` — Deploys OtterWiki to production nodes.
- `ansible-playbook -i ~/.hermes/inventories/sandbox/hosts.yml ~/homelab-iac/playbooks/otterwiki.yml` — Deploys OtterWiki to sandbox nodes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible:** An open-source automation tool that automates application deployment, configuration management, and application Orchestration.
- **Inventory:** A file that defines the hosts and groups that Ansible will manage.
- **Playbook:** A YAML file that defines the tasks to be executed on the managed hosts.
- **Role:** A reusable set of tasks, variables, and files that can be included in a playbook.
- **Systemd:** A system and service manager for Linux operating systems.
- **SSH:** A network protocol that provides secure remote login and other network services over an insecure network.
- **HTTP:** A protocol for transmitting data over the web.
- **HTTPS:** A secure version of HTTP that encrypts the data being transmitted.
- **Nginx:** An open-source web server and reverse proxy server.
- **Port:** A communication endpoint on a network device.
- **Service:** A process that runs in the background and provides a specific function.
- **Task:** A single action that Ansible will perform on a managed host.
- **Variable:** A value that can be used in a playbook or role.
- **Inventory:** A file that defines the hosts and groups that Ansible will manage.
- **Playbook:** A YAML file that defines the tasks to be executed on the managed hosts.
- **Role:** A reusable set of tasks, variables, and files that can be included in a playbook.
- **Systemd:** A system and service manager for Linux operating systems.
- **SSH:** A network protocol that provides secure remote login and other network services over an insecure network.
- **HTTP:** A protocol for transmitting data over the web.
- **HTTPS:** A secure version of HTTP that encrypts the data being transmitted.
- **Nginx:** An open-source web server and reverse proxy server.
- **Port:** A communication endpoint on a network device.
- **Service:** A process that runs in the background and provides a specific function.
- **Task:** A single action that Ansible will perform on a managed host.
- **Variable:** A value that can be used in a playbook or role.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 11:48 AM EST.*
