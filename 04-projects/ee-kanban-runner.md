# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform designed for hardware development cycles, including EVT (Engineering Validation Test), DVT (Design Validation Test), and PVT (Production Validation Test) phases. It integrates a visual Kanban board with an autonomous AI task runner that enforces a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase
2. **Gate** — Validation checkpoint before implementation begins
3. **Atomic Dev Decomposition** — Breaks work into isolated, individually testable units

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint, making it portable across cloud and local inference backends.

### High-Level Architecture

```
┌──────────────────────────────────────────────┐
│  Browser (Kanban UI on :8088)                │
│  - Board view, task cards, sandbox QA        │
└────────────────┬─────────────────────────────┘
                 │ HTTP / REST
┌────────────────▼─────────────────────────────┐
│  Deploy Target (Ansible-managed host)        │
│  - /api/lint  (server-side HTML/JS lint)     │
│  - /api/git/init  (per-project git repos)    │
│  - /api/project/archive  (archiving)         │
│  - LLM endpoint (user-configured)            │
└──────────────────────────────────────────────┘
```

The platform runs as a single deployable unit on any Linux host reachable via Ansible. No external database or message queue is required; state is stored in per-project Git repositories on the host filesystem.

## Configuration & Components

### Configuration Files

1. **`inventory.example.yml`** — Example inventory file for Ansible. Copy and modify this file to `inventory.yml` with your specific settings.
   ```yaml
   all:
     hosts:
       ee-runner:
         ansible_host: 192.168.1.100
         ansible_user: user
         kanban_port: 8088
         workspace_path: /home/user/workspace
   ```

2. **`deploy.yml`** — Ansible playbook to deploy the platform. Ensure you have the necessary roles and dependencies installed.

### Components

- **Kanban UI**: A web-based Kanban board accessible via HTTP on port `8088`.
- **API Endpoints**:
  - `/api/lint`: Server-side HTML/JS linter.
  - `/api/git/init`: Initializes per-project Git repositories.
  - `/api/project/archive`: Archives projects.
- **LLM Endpoint**: User-configurable OpenAI-compatible language model endpoint.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8088**: HTTP port for the Kanban UI.

### Systemd Service

Create a systemd service to manage the deployment:

```ini
[Unit]
Description=EE Kanban + Agnostic AI Runner
After=network.target

[Service]
User=user
Group=group
WorkingDirectory=/path/to/ee-runner
ExecStart=/usr/bin/python3 -m http.server 8088
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

1. **`deploy.yml`** — Deploys the platform using Ansible.
   ```yaml
   ---
   - name: Deploy EE Kanban + Agnostic AI Runner
     hosts: ee-runner
     become: yes
     tasks:
       - name: Copy configuration files
         copy:
           src: inventory.example.yml
           dest: inventory.yml
       - name: Initialize Git repositories
         command: "{{ workspace_path }}/ee-runner/scripts/init_git.sh"
       - name: Start Kanban UI
         systemd:
           name: ee-runner
           state: started
           enabled: yes
   ```

2. **`init_git.sh`** — Script to initialize per-project Git repositories.
   ```bash
   #!/bin/bash
   WORKSPACE="/home/user/workspace"
   cd $WORKSPACE/ee-runner
   git init
   git add .
   git commit -m "Initial commit"
   ```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM**: Large Language Model — A type of deep learning model that has been trained on a vast corpus of text to understand and generate human-like text.
- **EVT**: Engineering Validation Test — A phase in the hardware development process where the design is validated through testing.
- **DVT**: Design Validation Test — A phase in the hardware development process where the design is validated through testing.
- **PVT**: Production Validation Test — A phase in the hardware development process where the final product is validated through testing.
- **Kanban**: A visual management system that helps teams manage work items and improve productivity.
- **Ansible**: An open-source automation tool that automates application deployment, configuration management, and application orchestration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:54 PM EST.*
