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

1. **`inventory.example.yml`** — Example inventory file for Ansible.
2. **`deploy.yml`** — Ansible playbook for deploying the platform.
3. **`kanban-board.html`** — HTML file for the Kanban board UI.
4. **`server.js`** — Node.js server handling HTTP requests.
5. **`llm-runner.js`** — JavaScript for running LLM tasks.
6. **`unit-tests.js`** — JavaScript for running per-function unit tests.
7. **`sandbox-qa.js`** — JavaScript for rendering behavioral sandbox QA.

### Components

1. **Kanban Board** — Visual interface for managing tasks and workflow stages.
2. **Server-Side Linter** — `/api/lint` endpoint for linting HTML/JS code.
3. **Git Integration** — `/api/git/init` for initializing per-project Git repositories.
4. **Project Archiving** — `/api/project/archive` for archiving completed projects.
5. **LLM Task Runner** — Integration with OpenAI-compatible LLM endpoints for automated task execution.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8088** — Port for the Kanban board UI.

### Systemd Service

Create a systemd service file to manage the platform:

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

**`deploy.yml`** — Deploys the platform on a target host:

```yaml
---
- name: Deploy EE Kanban + Agnostic AI Runner
  hosts: all
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name:
          - nodejs
          - npm
        state: present

    - name: Copy files to target
      copy:
        src: "{{ item }}"
        dest: /opt/ee-kanban
      loop:
        - kanban-board.html
        - server.js
        - llm-runner.js
        - unit-tests.js
        - sandbox-qa.js

    - name: Install Node.js dependencies
      npm:
        path: /opt/ee-kanban
        state: present

    - name: Enable and start the service
      systemd:
        name: ee-kanban
        enabled: yes
        state: started
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM** — Large Language Model: A type of deep learning model designed to understand and generate human-like text.
- **EVT** — Engineering Validation Test: A phase in hardware development where the design is validated through testing.
- **DVT** — Design Validation Test: A phase in hardware development where the design is validated through testing.
- **PVT** — Production Validation Test: A phase in hardware development where the final product is validated through testing.
- **Kanban** — A visual workflow management system that helps teams manage work items and improve productivity.
- **Ansible** — An automation tool for configuration management, application deployment, and task automation.
- **Git** — A distributed version control system for tracking changes in source code during software development.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:50 AM EST.*
