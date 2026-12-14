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
5. **`llm_runner.py`** — Python script for running tasks through the configured LLM endpoint.
6. **`requirements.txt`** — Python dependencies.

### Components

- **Kanban Board**: A visual interface for managing tasks and workflows.
- **Server-Side Linter**: Ensures HTML/JS code quality before promotion.
- **Git Integration**: Manages per-project Git repositories for version control.
- **LLM Task Runner**: Executes tasks using a configured OpenAI-compatible LLM endpoint.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8088**: HTTP port for the Kanban board UI.

### Systemd Service

Create a systemd service to manage the platform:

```ini
[Unit]
Description=EE Kanban + Agnostic AI Runner
After=network.target

[Service]
User=youruser
Group=yourgroup
WorkingDirectory=/path/to/your/project
ExecStart=/usr/bin/python3 /path/to/your/project/kanban-board.py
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
    - name: Install dependencies
      pip:
        requirements: /path/to/your/project/requirements.txt

    - name: Copy files to deploy target
      copy:
        src: /path/to/your/project/
        dest: /opt/ee-kanban

    - name: Create systemd service
      systemd:
        name: ee-kanban
        state: started
        enabled: yes
        content: |
          [Unit]
          Description=EE Kanban + Agnostic AI Runner
          After=network.target

          [Service]
          User=youruser
          Group=yourgroup
          WorkingDirectory=/opt/ee-kanban
          ExecStart=/usr/bin/python3 /opt/ee-kanban/kanban-board.py
          Restart=always

          [Install]
          WantedBy=multi-user.target
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM**: Large Language Model, a type of deep learning model designed to understand and generate human-like text.
- **EVT**: Engineering Validation Test, the initial phase of hardware development where the design is validated.
- **DVT**: Design Validation Test, the phase where the design is validated before implementation.
- **PVT**: Production Validation Test, the final phase of hardware development where the product is validated for production.
- **Kanban**: A visual management system that helps teams manage work items and improve productivity.
- **Ansible**: An automation tool for IT infrastructure, enabling configuration management, application deployment, and task automation.
- **Git**: A distributed version control system for tracking changes in source code during software development.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:35 PM EST.*
