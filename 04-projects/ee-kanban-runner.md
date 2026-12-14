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

- **Kanban UI**: A web-based Kanban board for visualizing and managing tasks.
- **Server-Side Linter**: A service for linting HTML and JavaScript code.
- **Git Repositories**: Per-project repositories for storing code and project state.
- **LLM Endpoint**: An AI model endpoint for running tasks and generating responses.

### Configuration Files

- **`inventory.example.yml`**: An example inventory file for Ansible, which you need to copy and modify to suit your environment.
- **`deploy.yml`**: The Ansible playbook for deploying the platform.

### Configuration Steps

1. **Copy Inventory File**:
   ```bash
   cp inventory.example.yml inventory.yml
   ```

2. **Edit Inventory File**:
   - Set `ansible_host` to the IP address or hostname of your deploy target.
   - Set `ansible_user` to the username for SSH access.
   - Set `kanban_port` to the port on which the Kanban UI will run.
   - Set the paths for your workspace.

3. **Run Deployment**:
   ```bash
   ansible-playbook -i inventory.yml deploy.yml
   ```

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8088**: The port on which the Kanban UI is accessible via HTTP.

### Systemd Services

- **`ee-kanban.service`**: Manages the Kanban UI service.
- **`ee-linter.service`**: Manages the server-side HTML/JS linter service.
- **`ee-git.service`**: Manages the Git repository service.
- **`ee-llm.service`**: Manages the LLM endpoint service.

### Playbooks

- **`deploy.yml`**: Deploys the entire platform, including setting up the host, installing dependencies, and configuring services.
- **`lint.yml`**: Runs the server-side HTML/JS linter.
- **`git.yml`**: Initializes per-project Git repositories.
- **`llm.yml`**: Configures and starts the LLM endpoint service.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Kanban**: A visual workflow management system that helps teams manage and prioritize tasks.
- **LLM**: Large Language Model, a type of AI model that can understand and generate human-like text.
- **Ansible**: An automation tool for configuration management, application deployment, and task automation.
- **Git**: A distributed version control system for tracking changes in source code during software development.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:06 PM EST.*
