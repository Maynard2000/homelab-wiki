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

1. **`inventory.example.yml`** — Example inventory file to be copied and modified.
2. **`deploy.yml`** — Ansible playbook for deploying the platform.
3. **`kanban-board.html`** — HTML file for the Kanban board user interface.
4. **`server.js`** — Node.js server handling API requests and Kanban board logic.
5. **`unit-tests.js`** — JavaScript file for running per-function unit tests.
6. **`sandbox-qa.js`** — JavaScript file for rendering behavioral sandbox QA in `<iframe>`.

### Components

1. **Kanban Board** — Visual interface for managing tasks and workflows.
2. **API Endpoints** — `/api/lint`, `/api/git/init`, `/api/project/archive` for server-side operations.
3. **LLM Endpoint** — User-configurable endpoint for AI task execution.
4. **Unit Tests** — Automated tests for individual functions.
5. **Sandbox QA** — Behavioral tests rendered in an `<iframe>`.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8088** — Port for the Kanban board UI.

### Systemd Service

Create a systemd service file `ee-kanban.service`:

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

**`deploy.yml`**:

```yaml
---
- name: Deploy EE Kanban + Agnostic AI Runner
  hosts: all
  become: yes
  tasks:
    - name: Copy inventory file
      copy:
        src: inventory.example.yml
        dest: inventory.yml

    - name: Install dependencies
      npm:
        name: express, socket.io, openai
        state: present

    - name: Copy files to deploy target
      copy:
        src: "{{ item }}"
        dest: /path/to/deploy
      loop:
        - kanban-board.html
        - server.js
        - unit-tests.js
        - sandbox-qa.js

    - name: Start service
      systemd:
        name: ee-kanban
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM**: Large Language Model — A type of deep learning model that has been trained on a vast corpus of text to understand and generate human-like text.
- **EVT**: Engineering Validation Test — A phase in hardware development where the design is validated through testing.
- **DVT**: Design Validation Test — A phase in hardware development where the design is validated through testing.
- **PVT**: Production Validation Test — A phase in hardware development where the final product is validated through testing.
- **Kanban**: A visual management system that helps teams manage work items and improve productivity.
- **Ansible**: An automation tool for IT infrastructure management.
- **Node.js**: A JavaScript runtime built on Chrome's V8 JavaScript engine.
- **Express**: A web application framework for Node.js.
- **Socket.IO**: A library that enables real-time, bidirectional and event-based communication between web browsers and servers.
- **OpenAI**: A research organization focused on developing and advancing artificial intelligence.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 11:25 AM EST.*
