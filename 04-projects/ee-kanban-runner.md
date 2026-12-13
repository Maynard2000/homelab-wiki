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

1. **`inventory.example.yml`** — Example inventory file to configure Ansible.
2. **`deploy.yml`** — Ansible playbook to deploy the platform.
3. **`kanban-board.js`** — JavaScript file for the Kanban board UI.
4. **`api-server.js`** — Node.js server handling API requests.
5. **`llm-integration.js`** — JavaScript file for integrating with the LLM endpoint.
6. **`unit-tests.js`** — JavaScript file for running per-function unit tests.
7. **`sandbox-qa.js`** — JavaScript file for rendering behavioral sandbox QA.

### Components

1. **Kanban Board UI** — A web-based Kanban board accessible via HTTP on port 8088.
2. **API Server** — A Node.js server handling HTTP/REST requests for linting, Git initialization, project archiving, and LLM integration.
3. **LLM Integration** — A module for integrating with the user-configured OpenAI-compatible LLM endpoint.
4. **Unit Tests** — A module for running per-function unit tests.
5. **Sandbox QA** — A module for rendering behavioral sandbox QA using `<iframe>`.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8088** — HTTP port for the Kanban board UI.

### Systemd Service

Create a systemd service file to manage the API server:

```ini
[Unit]
Description=EE Kanban + Agnostic AI Runner API Server
After=network.target

[Service]
User=youruser
Group=yourgroup
ExecStart=/usr/bin/node /path/to/api-server.js
Restart=always

[Install]
WantedBy=multi-user.target
```

### Ansible Playbook

The `deploy.yml` playbook automates the deployment process:

```yaml
---
- name: Deploy EE Kanban + Agnostic AI Runner
  hosts: all
  become: yes
  vars_files:
    - inventory.yml
  tasks:
    - name: Install dependencies
      apt:
        name:
          - nodejs
          - npm
        state: present

    - name: Copy files to deploy target
      copy:
        src: "{{ item }}"
        dest: /path/to/deploy/target/{{ item }}
      loop:
        - kanban-board.js
        - api-server.js
        - llm-integration.js
        - unit-tests.js
        - sandbox-qa.js

    - name: Start API server
      systemd:
        name: ee-kanban-api
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM** — Large Language Model: A type of deep learning model designed to understand and generate human-like text.
- **EVT** — Engineering Validation Test: The phase of hardware development where the design is validated through testing.
- **DVT** — Design Validation Test: The phase of hardware development where the design is validated through testing.
- **PVT** — Production Validation Test: The phase of hardware development where the design is validated through testing in a production-like environment.
- **Kanban** — A visual management system that helps teams manage work items and improve productivity.
- **Ansible** — An open-source automation tool for configuration management, application deployment, and task automation.
- **Git** — A distributed version control system for tracking changes in source code during software development.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 10:06 AM EST.*
