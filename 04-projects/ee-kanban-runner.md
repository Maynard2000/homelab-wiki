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

- **Kanban UI**: A web-based Kanban board accessible via HTTP on port 8088.
- **API Endpoints**:
  - `/api/lint`: Server-side HTML/JS linter.
  - `/api/git/init`: Initializes per-project Git repositories.
  - `/api/project/archive`: Archives projects.
- **LLM Endpoint**: User-configurable OpenAI-compatible language model for AI-driven task execution.

### Configuration Files

- **`inventory.example.yml`**: Example inventory file for Ansible, to be copied and modified as `inventory.yml`.
- **`deploy.yml`**: Ansible playbook for deploying the platform.

## Deployment/Wiring

### Ports

- **8088**: HTTP port for the Kanban UI.

### Systemd Service

A systemd service is provided to manage the deployment and operation of the platform. The service file is typically located at `/etc/systemd/system/ee-kanban.service`.

### Playbooks

The deployment is managed using Ansible playbooks. The main playbook is `deploy.yml`, which uses the inventory file `inventory.yml` to configure and deploy the platform.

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

### Example Deployment Command

```bash
ansible-playbook -i inventory.yml deploy.yml
```

### Accessing the Kanban UI

After deployment, the Kanban UI can be accessed via a web browser at `http://<ansible_host>:8088`. Users can enter their OpenAI-compatible LLM endpoint URL(s) in the top bar to configure the AI task runner.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM**: Large Language Model
- **EVT**: Engineering Validation Test
- **DVT**: Design Validation Test
- **PVT**: Production Validation Test
- **Kanban**: A visual workflow management system
- **Ansible**: An automation tool for IT infrastructure
- **Git**: A distributed version control system
- **HTML/JS**: Hypertext Markup Language and JavaScript for web development
- **REST**: Representational State Transfer, a protocol for communication between systems

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:28 AM EST.*
