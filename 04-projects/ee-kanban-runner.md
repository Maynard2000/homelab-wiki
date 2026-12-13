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

1. **`inventory.example.yml`** — Example inventory file for Ansible. Copy this to `inventory.yml` and set `ansible_host`, `ansible_user`, `kanban_port`, and workspace paths.
2. **`deploy.yml`** — Ansible playbook for deploying the platform.

### Components

1. **Kanban UI** — A web-based Kanban board accessible via HTTP on port `8088`.
2. **API Endpoints**:
   - `/api/lint` — Server-side HTML/JS linter.
   - `/api/git/init` — Initializes per-project Git repositories.
   - `/api/project/archive` — Archives projects.
3. **LLM Endpoint** — User-configurable OpenAI-compatible language model endpoint.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **8088** — HTTP port for the Kanban UI.

### systemd Service

A systemd service file (`ee-kanban.service`) is provided to manage the platform as a service.

### Ansible Playbook

The `deploy.yml` playbook automates the deployment process:

1. **Inventory Setup** — Configures the Ansible inventory file.
2. **Dependencies** — Installs required dependencies.
3. **Deployment** — Deploys the platform on the target host.

### Example Inventory File (`inventory.yml`)

```yaml
all:
  hosts:
    ee-kanban-host:
      ansible_host: 192.168.1.100
      ansible_user: user
      kanban_port: 8088
      workspace_path: /home/user/ee-kanban
```

### Running the Deployment

1. Copy `inventory.example.yml` to `inventory.yml` and set the necessary variables.
2. Run the deployment playbook:

   ```bash
   ansible-playbook -i inventory.yml deploy.yml
   ```

3. Access the Kanban UI at `http://<ansible_host>:8088`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM** — Large Language Model: A type of deep learning model designed to understand and generate human-like text.
- **EVT** — Engineering Validation Test: The initial phase of hardware development where the design is validated.
- **DVT** — Design Validation Test: The phase where the design is further validated before implementation.
- **PVT** — Production Validation Test: The final phase where the hardware is tested in a production-like environment.
- **Kanban** — A visual management system that helps teams manage work items and improve productivity.
- **Ansible** — An automation tool for configuration management, application deployment, and task automation.
- **Git** — A distributed version control system for tracking changes in source code during software development.
- **HTML/JS** — HyperText Markup Language and JavaScript, used for building web-based user interfaces.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:32 PM EST.*
