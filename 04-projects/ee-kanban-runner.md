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
- **LLM Endpoint**: User-configurable OpenAI-compatible language model for AI task execution.

### Configuration Files

- **`inventory.example.yml`**: Example inventory file for Ansible deployment.
- **`deploy.yml`**: Ansible playbook for deploying the platform.

### Configuration Steps

1. **Copy `inventory.example.yml` to `inventory.yml`**:
   ```bash
   cp inventory.example.yml inventory.yml
   ```

2. **Edit `inventory.yml`**:
   - Set `ansible_host`: The IP address or hostname of the deploy target.
   - Set `ansible_user`: The username for SSH access.
   - Set `kanban_port`: The port on which the Kanban UI will be accessible (default is 8088).
   - Set workspace paths for projects.

3. **Run the Ansible playbook**:
   ```bash
   ansible-playbook -i inventory.yml deploy.yml
   ```

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8088**: HTTP port for the Kanban UI.
- **22**: SSH port for Ansible deployment.

### Systemd Service

A systemd service is provided to manage the platform. The service file is located at `/etc/systemd/system/ee-kanban.service`. Ensure it is enabled and started:

```bash
sudo systemctl enable ee-kanban.service
sudo systemctl start ee-kanban.service
```

### Ansible Playbook

The `deploy.yml` playbook automates the deployment process. It performs the following tasks:

1. **Install dependencies**: Installs necessary packages on the deploy target.
2. **Clone the repository**: Clones the EE Kanban repository to the specified workspace.
3. **Configure the environment**: Sets up the environment variables and configuration files.
4. **Start the Kanban UI**: Starts the Kanban UI service.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM**: Large Language Model
- **EVT**: Engineering Validation Test
- **DVT**: Design Validation Test
- **PVT**: Production Validation Test
- **Kanban**: Agile project management method using a visual board
- **Ansible**: Automation tool for IT infrastructure
- **Git**: Distributed version control system
- **HTML/JS**: Hypertext Markup Language and JavaScript for web development
- **LLM-agnostic**: Capable of working with any OpenAI-compatible language model

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:09 PM EST.*
