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

- **`inventory.example.yml`**: Example inventory file for Ansible. Copy and modify this file to `inventory.yml` and set `ansible_host`, `ansible_user`, `kanban_port`, and workspace paths.
- **`deploy.yml`**: Ansible playbook to deploy the platform.

### Components

- **Kanban UI**: A web-based Kanban board accessible via `http://<ansible_host>:8088`.
- **Server-side HTML/JS Linter**: Endpoint `/api/lint` for linting HTML and JavaScript files.
- **Per-Project Git Repositories**: Managed via `/api/git/init` to initialize and manage project-specific Git repositories.
- **Archiving**: Endpoint `/api/project/archive` for archiving project data.
- **LLM Endpoint**: User-configurable endpoint for AI task execution.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8088**: Port for the Kanban UI.

### Systemd

- **Service File**: `ee-kanban.service` to manage the platform as a systemd service.

### Playbooks

- **`deploy.yml`**: Main playbook to deploy the platform.
- **`roles/`**: Directory containing roles for various components like `web`, `api`, and `llm`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM**: Large Language Model, a type of deep learning model that has been trained on a vast corpus of text to understand and generate human-like text.
- **Kanban**: A visual management tool that helps teams manage work items and visualize the workflow.
- **EVT**: Engineering Validation Test, the initial phase of hardware development where the design is validated.
- **DVT**: Design Validation Test, the phase where the design is validated before implementation.
- **PVT**: Production Validation Test, the final phase where the hardware is validated before production.
- **Ansible**: An open-source automation tool for configuration management, application deployment, and task automation.
- **Git**: A distributed version control system for tracking changes in source code during software development.
- **LLM-agnostic**: Capable of working with any Large Language Model, making it versatile across different platforms and backends.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:27 PM EST.*
