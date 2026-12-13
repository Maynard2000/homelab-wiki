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
4. **`server.js`** — Node.js server handling API requests and serving the Kanban board.
5. **`lint.js`** — Server-side HTML/JS linter.
6. **`git-init.js`** — Script for initializing per-project Git repositories.
7. **`archive.js`** — Script for archiving projects.
8. **`llm-runner.js`** — Script for running tasks through the configured LLM endpoint.

### Components

- **Kanban Board**: A visual interface for managing tasks and workflows.
- **API Endpoints**: `/api/lint`, `/api/git/init`, `/api/project/archive`, and `/api/llm/run` for server-side operations.
- **LLM Runner**: A component that executes tasks using the configured LLM endpoint.
- **Unit Tests**: Automated tests for individual functions.
- **Sandbox QA**: A behavioral sandbox for testing code in a controlled environment.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **8088**: HTTP server for the Kanban board UI.

### systemd Services

1. **`ee-kanban.service`** — Manages the Node.js server for the Kanban board.
2. **`ee-lint.service`** — Manages the server-side HTML/JS linter.
3. **`ee-git-init.service`** — Manages the script for initializing per-project Git repositories.
4. **`ee-archive.service`** — Manages the script for archiving projects.
5. **`ee-llm-runner.service`** — Manages the script for running tasks through the configured LLM endpoint.

### Playbooks

1. **`inventory.example.yml`** — Example inventory file for Ansible.
2. **`deploy.yml`** — Ansible playbook for deploying the platform.

### Example Inventory File (`inventory.example.yml`)

```yaml
all:
  hosts:
    ee-kanban-host:
      ansible_host: 192.168.1.100
      ansible_user: user
      kanban_port: 8088
      workspace_path: /home/user/ee-kanban
```

### Deployment Steps

1. Copy `inventory.example.yml` to `inventory.yml` and set `ansible_host`, `ansible_user`, `kanban_port`, and workspace paths.
2. Run:
   ```bash
   ansible-playbook -i inventory.yml deploy.yml
   ```
3. Open `http://<ansible_host>:8088` and enter your OpenAI-compatible LLM endpoint URL(s) in the top bar.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM**: Large Language Model
- **EVT**: Engineering Validation Test
- **DVT**: Design Validation Test
- **PVT**: Production Validation Test
- **Kanban**: A visual workflow management system
- **Ansible**: An automation tool for configuration management, application deployment, and task automation
- **Git**: A distributed version control system
- **HTML/JS**: Hypertext Markup Language and JavaScript
- **REST**: Representational State Transfer, a set of architectural constraints that allows for the building of scalable web services

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:48 PM EST.*
