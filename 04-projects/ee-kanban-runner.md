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

1. **`inventory.example.yml`** — Example inventory file for Ansible. Rename to `inventory.yml` and set `ansible_host`, `ansible_user`, `kanban_port`, and workspace paths.
2. **`deploy.yml`** — Ansible playbook to deploy the platform.
3. **`kanban-board.html`** — HTML file for the Kanban board UI.
4. **`api.py`** — Python script handling HTTP requests for linting, Git initialization, and project archiving.
5. **`llm.py`** — Python script for interacting with the LLM endpoint.

### Components

- **Kanban Board**: A visual interface for managing tasks and workflows.
- **LLM Endpoint**: An OpenAI-compatible language model for automated task execution and validation.
- **Git Repositories**: Per-project repositories for storing code and project state.
- **API Endpoints**: RESTful API for linting, Git operations, and project management.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8088**: Port for the Kanban board UI.
- **8000**: Port for the LLM endpoint (if not using a reverse proxy).

### Systemd Service

Create a systemd service file to manage the platform:

```ini
[Unit]
Description=EE Kanban + Agnostic AI Runner
After=network.target

[Service]
User=youruser
Group=yourgroup
WorkingDirectory=/path/to/your/project
ExecStart=/usr/bin/python3 api.py
Restart=always

[Install]
WantedBy=multi-user.target
```

### Ansible Playbook

The `deploy.yml` playbook should include tasks for:

1. Installing dependencies.
2. Setting up the web server (e.g., Flask).
3. Configuring the LLM endpoint.
4. Starting the service.

Example task:

```yaml
- name: Install dependencies
  apt:
    name:
      - python3
      - python3-pip
    state: present

- name: Install Python packages
  pip:
    name:
      - flask
      - requests
    state: present

- name: Copy files to deploy target
  copy:
    src: "{{ item }}"
    dest: "/path/to/your/project/{{ item }}"
  loop:
    - api.py
    - kanban-board.html
    - llm.py

- name: Start the service
  systemd:
    name: ee-kanban-runner
    state: started
    enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM**: Large Language Model — A type of deep learning model designed to understand and generate human-like text.
- **EVT**: Engineering Validation Test — The initial phase of hardware development where the design is validated.
- **DVT**: Design Validation Test — The phase where the design is validated before implementation.
- **PVT**: Production Validation Test — The final phase where the hardware is validated in a production-like environment.
- **Kanban**: A visual management tool for workflow optimization.
- **Ansible**: An automation tool for configuration management, application deployment, and task automation.
- **Git**: A distributed version control system for tracking changes in source code during software development.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:51 PM EST.*
