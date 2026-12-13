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
3. **`kanban.py`** — Python script for the Kanban board backend.
4. **`llm_runner.py`** — Python script for the AI task runner.
5. **`static/`** — Directory containing static files for the Kanban UI.
6. **`templates/`** — Directory containing Jinja2 templates for the Kanban UI.

### Components

1. **Kanban Board UI** — A web-based Kanban board accessible via HTTP on port 8088.
2. **Server-Side Linter** — A REST API endpoint (`/api/lint`) for linting HTML/JS files.
3. **Git Repository Management** — REST API endpoints (`/api/git/init`, `/api/project/archive`) for managing per-project Git repositories.
4. **LLM Task Runner** — A REST API endpoint for running tasks using an LLM endpoint provided by the user.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8088** — HTTP port for the Kanban board UI.

### Systemd Service

Create a systemd service file (`/etc/systemd/system/ee-kanban.service`) to manage the platform:

```ini
[Unit]
Description=EE Kanban + Agnostic AI Runner
After=network.target

[Service]
User=youruser
Group=yourgroup
WorkingDirectory=/path/to/ee-kanban
ExecStart=/usr/bin/python3 kanban.py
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
  tasks:
    - name: Install dependencies
      apt:
        name:
          - python3
          - python3-pip
        state: present

    - name: Copy files to deploy target
      copy:
        src: "{{ item }}"
        dest: "/path/to/ee-kanban/{{ item }}"
      loop:
        - kanban.py
        - llm_runner.py
        - static/
        - templates/

    - name: Install Python dependencies
      pip:
        requirements: requirements.txt

    - name: Start and enable the service
      systemd:
        name: ee-kanban
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM** — Large Language Model: A type of deep learning model that has been trained on a vast corpus of text to understand and generate human-like text.
- **Kanban** — A visual management system that helps teams manage work items and improve productivity.
- **EVT** — Engineering Validation Test: The phase of hardware development where the design is validated through testing.
- **DVT** — Design Validation Test: The phase of hardware development where the design is validated through testing.
- **PVT** — Production Validation Test: The phase of hardware development where the final product is validated through testing.
- **Ansible** — An open-source automation tool for configuration management, application deployment, and task automation.
- **REST** — Representational State Transfer: A set of architectural constraints and protocols for building web services.
- **Git** — A distributed version control system for tracking changes in source code during software development.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:06 PM EST.*
