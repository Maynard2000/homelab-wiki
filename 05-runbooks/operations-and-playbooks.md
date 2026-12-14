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

Playbooks are located in `~/homelab-iac/playbooks/` and are organized by functionality. Key playbooks include:

- `otterwiki.yml` — Manages the OtterWiki installation.
- `pihole.yml` — Configures Pi-hole DNS sinkhole.
- `home-assistant.yml` — Deploys Home Assistant.

### Roles

Roles are used to encapsulate reusable configurations. Key roles include:

- `common` — Base configurations shared across all nodes.
- `services` — Manages systemd services.
- `docker` — Installs and configures Docker.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **SSH** (`22`) — Used for remote management.
- **HTTP/HTTPS** (`80`, `443`) — Used by web services.
- **Docker Registry** (`5000`) — Used for private Docker images.

### systemd

Systemd services are managed through Ansible roles. Key services include:

- `docker.service` — Manages Docker daemon.
- `nginx.service` — Manages Nginx web server.
- `pihole-FTL.service` — Manages Pi-hole DNS sinkhole.

### Playbooks

Playbooks are executed using the `ansible-playbook` command. Key commands include:

- `ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml` — Deploys OtterWiki.
- `ansible-playbook -i ~/.hermes/inventories/sandbox/hosts.yml ~/homelab-iac/playbooks/pihole.yml` — Configures Pi-hole on sandbox nodes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible** — Open-source automation tool for configuration management, application deployment, and task automation.
- **Inventory** — File that defines the list of managed hosts and their properties.
- **Playbook** — YAML file that defines a series of tasks to be executed on managed hosts.
- **Role** — Collection of tasks, variables, and files that encapsulate a specific functionality.
- **Systemd** — System and service manager for Linux operating systems.
- **SSH** — Secure Shell protocol for secure remote login and command execution.
- **Docker** — Platform for building, shipping, and running containerized applications.
- **Pi-hole** — DNS sinkhole that blocks ads and trackers.
- **Scout & Surgeon** — Pipeline for safe code editing with deterministic syntax and cross-file contract verification.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:48 PM EST.*
