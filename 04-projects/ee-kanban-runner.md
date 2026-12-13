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

1. **inventory.example.yml** — Copy this file to `inventory.yml` and set `ansible_host`, `ansible_user`, `kanban_port`, and workspace paths.
2. **deploy.yml** — Ansible playbook for deploying the platform.
3. **kanban-board.html** — HTML file for the Kanban board UI.
4. **server.js** — Node.js server handling HTTP requests and interacting with Git repositories.
5. **lint.js** — Server-side HTML/JS linter.
6. **git-init.js** — Initializes per-project Git repositories.
7. **archive.js** — Handles project archiving.
8. **llm-proxy.js** — Proxies requests to the user-configured LLM endpoint.

### Components

- **Kanban Board**: Visual interface for managing tasks and workflows.
- **Server**: Node.js server handling HTTP requests and interacting with Git repositories.
- **Linting**: Server-side HTML/JS linter to ensure code quality.
- **Git Management**: Initializes and manages per-project Git repositories.
- **Archiving**: Handles project archiving and state management.
- **LLM Proxy**: Proxies requests to the user-configured LLM endpoint for AI-driven task execution.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8088**: HTTP port for the Kanban board UI.
- **22**: SSH port for Ansible deployment.

### Systemd Services

1. **ee-kanban.service** — Manages the Node.js server.
2. **ee-lint.service** — Manages the server-side HTML/JS linter.
3. **ee-git-init.service** — Manages the Git repository initialization.
4. **ee-archive.service** — Manages project archiving.
5. **ee-llm-proxy.service** — Manages the LLM proxy service.

### Ansible Playbooks

1. **inventory.yml**: Configuration file for Ansible inventory.
2. **deploy.yml**: Ansible playbook for deploying the platform.

### Example Deployment

1. **Copy Configuration File**:
   ```bash
   cp inventory.example.yml inventory.yml
   ```

2. **Set Configuration**:
   Edit `inventory.yml` to set `ansible_host`, `ansible_user`, `kanban_port`, and workspace paths.

3. **Run Deployment**:
   ```bash
   ansible-playbook -i inventory.yml deploy.yml
   ```

4. **Access Kanban Board**:
   Open `http://<ansible_host>:8088` in your browser.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **EVT**: Engineering Validation Test
- **DVT**: Design Validation Test
- **PVT**: Production Validation Test
- **LLM**: Large Language Model
- **Ansible**: Configuration management tool
- **Kanban**: Visual workflow management system
- **Git**: Distributed version control system
- **LLM-agnostic**: Not tied to a specific LLM, compatible with any OpenAI-compatible endpoint

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:13 PM EST.*
