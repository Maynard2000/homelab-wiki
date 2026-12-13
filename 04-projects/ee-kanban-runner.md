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

- **Kanban UI**: A web-based Kanban board for managing tasks and workflows.
- **Server-Side Linter**: A service to lint HTML and JavaScript code.
- **Git Integration**: Manages per-project Git repositories.
- **LLM Task Runner**: Executes tasks using an OpenAI-compatible language model.

### Configuration Files

- **`inventory.example.yml`**: Example Ansible inventory file to be copied and modified.
- **`deploy.yml`**: Ansible playbook for deploying the platform.

### Configuration Steps

1. **Copy and Modify Inventory File**:
   ```bash
   cp inventory.example.yml inventory.yml
   ```
   Edit `inventory.yml` to set:
   - `ansible_host`: The IP address or hostname of the deploy target.
   - `ansible_user`: The username for SSH access.
   - `kanban_port`: The port on which the Kanban UI will run (default is 8088).
   - Workspace paths for projects.

2. **Run Deployment**:
   ```bash
   ansible-playbook -i inventory.yml deploy.yml
   ```

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8088**: The port on which the Kanban UI is accessible via HTTP.

### Systemd Services

- **`ee-kanban.service`**: Manages the Kanban UI service.
- **`ee-linter.service`**: Manages the server-side HTML/JS linter service.
- **`ee-git.service`**: Manages the Git integration service.
- **`ee-llm.service`**: Manages the LLM task runner service.

### Playbooks

- **`deploy.yml`**: Deploys the entire platform.
- **`lint.yml`**: Lints HTML and JavaScript code.
- **`git.yml`**: Manages per-project Git repositories.
- **`llm.yml`**: Configures and runs the LLM task runner.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Kanban**: A visual system for managing work items in a project.
- **LLM**: Large Language Model, a type of artificial intelligence model designed to understand and generate human-like text.
- **Ansible**: An open-source automation tool for configuration management, application deployment, and task automation.
- **Git**: A distributed version control system for tracking changes in source code during software development.
- **HTML/JS**: Hypertext Markup Language and JavaScript, used to create and interact with web pages.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:46 PM EST.*
