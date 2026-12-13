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

1. **inventory.example.yml** — Example inventory file for Ansible.
2. **deploy.yml** — Ansible playbook for deploying the platform.
3. **kanban.js** — JavaScript for the Kanban board UI.
4. **server.js** — Node.js server handling API requests and serving the Kanban UI.

### Components

1. **Kanban Board** — Visual interface for managing tasks and workflows.
2. **API Endpoints** — `/api/lint`, `/api/git/init`, `/api/project/archive` for server-side operations.
3. **LLM Endpoint** — User-configurable OpenAI-compatible endpoint for AI task execution.

## Deployment/Wiring

### Ports

- **8088** — HTTP port for the Kanban board UI.

### Systemd Service

Create a systemd service to manage the platform:

```ini
[Unit]
Description=EE Kanban + Agnostic AI Runner
After=network.target

[Service]
User=youruser
Group=yourgroup
ExecStart=/usr/bin/node server.js
Restart=always

[Install]
WantedBy=multi-user.target
```

### Ansible Playbook

```yaml
---
- name: Deploy EE Kanban + Agnostic AI Runner
  hosts: deploy_target
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name:
          - nodejs
          - npm
        state: present

    - name: Copy files
      copy:
        src: "{{ item.src }}"
        dest: "{{ item.dest }}"
      loop:
        - { src: "kanban.js", dest: "/opt/ee-kanban/kanban.js" }
        - { src: "server.js", dest: "/opt/ee-kanban/server.js" }

    - name: Install Node.js packages
      npm:
        path: /opt/ee-kanban
        state: present

    - name: Start service
      systemd:
        name: ee-kanban
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM** — Large Language Model: A type of deep learning model designed to understand and generate human-like text.
- **EVT** — Engineering Validation Test: The initial phase of hardware development where the design is validated through testing.
- **DVT** — Design Validation Test: The phase where the design is further validated before implementation.
- **PVT** — Production Validation Test: The final phase where the hardware is tested in a production-like environment.
- **Kanban** — A visual workflow management system that helps teams manage and prioritize work.
- **Ansible** — An automation tool for configuration management, application deployment, and task automation.
- **Git** — A distributed version control system for tracking changes in source code during software development.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:28 PM EST.*
