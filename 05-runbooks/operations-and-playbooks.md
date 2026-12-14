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

- `otterwiki.yml` — Deploys and configures OtterWiki.
- `pihole.yml` — Installs and configures Pi-hole.
- `systemd_service.yml` — Manages systemd services across all nodes.

### Roles

Roles are stored in `~/homelab-iac/roles/` and are organized by functionality. Key roles include:

- `otterwiki` — Manages OtterWiki installation and configuration.
- `pihole` — Manages Pi-hole installation and configuration.
- `systemd_service` — Manages systemd services.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **SSH:** 22 (default)
- **HTTP:** 80
- **HTTPS:** 443
- **Nginx:** 8080
- **Ansible:** 2222 (for inventory management)

### systemd

Systemd services are managed through playbooks located in `~/homelab-iac/playbooks/systemd_service.yml`. Key services include:

- `otterwiki.service` — Manages OtterWiki service.
- `pihole.service` — Manages Pi-hole service.

### Playbooks

Playbooks are located in `~/homelab-iac/playbooks/` and are organized by functionality. Key playbooks include:

- `otterwiki.yml` — Deploys and configures OtterWiki.
- `pihole.yml` — Installs and configures Pi-hole.
- `systemd_service.yml` — Manages systemd services across all nodes.

### Deployment Steps

1. **Inventory Setup:**
   - Ensure the correct inventory file is selected based on the deployment tier (production or sandbox).
   - Verify `ansible_connection` is set to `ssh` in the inventory file.

2. **Run Playbooks:**
   - Use the following command to run a playbook:
     ```bash
     ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml
     ```
   - For sandbox deployments, use:
     ```bash
     ansible-playbook -i ~/.hermes/inventories/sandbox/hosts.yml ~/homelab-iac/playbooks/otterwiki.yml
     ```

3. **Verify Deployment:**
   - After running the playbook, verify that the service is running correctly:
     ```bash
     ansible -i ~/homelab-iac/inventory.ini all -m service -a name=otterwiki state=started
     ```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible:** An open-source automation tool for configuration management, application deployment, and task automation.
- **Inventory:** A file that defines the list of managed hosts and their variables.
- **Playbook:** A YAML file that contains a set of instructions to be executed on managed hosts.
- **Role:** A reusable set of tasks and variables that can be included in a playbook.
- **Systemd:** A system and service manager for Linux operating systems.
- **SSH:** A network protocol that provides secure encrypted communication between two computers.
- **TLS/SSL:** A protocol for establishing secure connections over the internet.
- **REST:** A set of architectural principles for building web services.
- **API:** Application Programming Interface, a set of rules and protocols for building and interacting with software applications.
- **CI/CD:** Continuous Integration/Continuous Deployment, a set of practices that automate the integration and deployment of code changes.
- **CI/CD Pipeline:** A series of automated steps that transform code changes into deployable software.
- **Docker:** An open-source platform for developing, shipping, and running applications in containers.
- **Kubernetes:** An open-source container orchestration platform that automates the deployment, scaling, and management of containerized applications.
- **CI/CD Tools:** Tools used to automate the integration and deployment of code changes, such as Jenkins, GitLab CI, and CircleCI.
- **CI/CD Pipelines:** A series of automated steps that transform code changes into deployable software, such as build, test, and deploy.
- **CI/CD Pipeline Stages:** The different stages of a CI/CD pipeline, such as source control, build, test, and deploy.
- **CI/CD Pipeline Artifacts:** The files and data produced by a CI/CD pipeline, such as build artifacts and test results.
- **CI/CD Pipeline Triggers:** The events that trigger a CI/CD pipeline, such as code commits or pull requests.
- **CI/CD Pipeline Notifications:** The alerts and notifications sent by a CI/CD pipeline, such as build failures or deployment successes.
- **CI/CD Pipeline Metrics:** The data collected by a CI/CD pipeline, such as build times and deployment frequencies.
- **CI/CD Pipeline Analytics:** The analysis of CI/CD pipeline metrics, such as identifying bottlenecks and optimizing performance.
- **CI/CD Pipeline Automation:** The automation of CI/CD pipeline tasks, such as building and deploying code changes.
- **CI/CD Pipeline Integration:** The integration of CI/CD pipeline tools and services, such as integrating a CI/CD pipeline with a version control system.
- **CI/CD Pipeline Security:** The security of CI/CD pipeline data and processes, such as protecting sensitive code and preventing unauthorized access.
- **CI/CD Pipeline Compliance:** The compliance of CI/CD pipeline data and processes with industry standards and regulations, such as GDPR and HIPAA.
- **CI/CD Pipeline Scalability:** The ability of a CI/CD pipeline to handle increasing loads and scale with the growth of an organization.
- **CI/CD Pipeline Performance:** The efficiency and effectiveness of a CI/CD pipeline, such as minimizing build times and maximizing deployment frequencies.
- **CI/CD Pipeline Reliability:** The reliability of a CI/CD pipeline, such as ensuring that code changes are deployed successfully and consistently.
- **CI/CD Pipeline Efficiency:** The efficiency of a CI/CD pipeline,

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:58 PM EST.*
