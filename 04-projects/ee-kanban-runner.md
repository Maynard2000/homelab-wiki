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

### Components

- **Kanban UI**: A web-based interface for managing tasks and workflows.
- **LLM Endpoint**: An AI language model used for automated task execution and validation.
- **Git Repositories**: Stores project-specific code and metadata.
- **Server-Side Linter**: Ensures code quality before promotion.
- **Archiving**: Manages the lifecycle of project data.

### Configuration Files

- **`inventory.yml`**: Ansible inventory file specifying the target host and configuration.
- **`deploy.yml`**: Ansible playbook for deploying the platform.
- **`README.md`**: Project documentation and quickstart guide.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8088**: HTTP port for the Kanban UI.
- **22**: SSH port for Ansible deployment.

### Systemd Services

- **`ee-kanban.service`**: Manages the Kanban UI service.
- **`ee-lint.service`**: Manages the server-side HTML/JS linter service.
- **`ee-git.service`**: Manages the Git repository service.
- **`ee-archive.service`**: Manages the project archiving service.

### Playbooks

- **`deploy.yml`**: Deploys the platform on the target host.
- **`lint.yml`**: Runs server-side HTML/JS linting.
- **`git_init.yml`**: Initializes per-project Git repositories.
- **`archive.yml`**: Manages project archiving.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM**: Large Language Model, an AI system that can understand and generate human-like text.
- **EVT**: Engineering Validation Test, the initial phase of hardware development.
- **DVT**: Design Validation Test, the phase where the design is validated.
- **PVT**: Production Validation Test, the final phase where the hardware is validated for production.
- **Kanban**: A project management method that uses a visual board to track tasks and workflows.
- **Ansible**: An automation tool for IT infrastructure management.
- **Git**: A distributed version control system.
- **HTML/JS**: Hypertext Markup Language and JavaScript, used for web development.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 10:44 AM EST.*
