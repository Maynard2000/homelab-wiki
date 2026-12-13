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

- **`inventory.example.yml`**: Example inventory file for Ansible. Copy this to `inventory.yml` and set `ansible_host`, `ansible_user`, `kanban_port`, and workspace paths.
- **`deploy.yml`**: Ansible playbook to deploy the platform.

### Components

- **Kanban UI**: A web-based Kanban board accessible via HTTP on port `:8088`.
- **API Endpoints**:
  - `/api/lint`: Server-side HTML/JS linter.
  - `/api/git/init`: Initializes per-project Git repositories.
  - `/api/project/archive`: Archives projects.
- **LLM Endpoint**: User-configurable OpenAI-compatible language model endpoint.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8088**: HTTP port for the Kanban UI.

### Systemd Service

A systemd service is provided to manage the deployment and operation of the platform.

- **`ee-kanban.service`**: Manages the deployment and operation of the platform.

### Playbooks

- **`deploy.yml`**: Ansible playbook to deploy the platform.
- **`inventory.example.yml`**: Example inventory file for Ansible.

### Example Deployment

1. **Copy Inventory File**:
   ```bash
   cp inventory.example.yml inventory.yml
   ```

2. **Edit Inventory File**:
   Set `ansible_host`, `ansible_user`, `kanban_port`, and workspace paths.

3. **Run Deployment Playbook**:
   ```bash
   ansible-playbook -i inventory.yml deploy.yml
   ```

4. **Access Kanban UI**:
   Open `http://<ansible_host>:8088` in your browser.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM**: Large Language Model
- **EVT**: Engineering Validation Test
- **DVT**: Design Validation Test
- **PVT**: Production Validation Test
- **Kanban**: Visual workflow management system
- **Ansible**: Automation tool for IT infrastructure
- **Git**: Distributed version control system
- **HTML/JS**: Hypertext Markup Language and JavaScript for web development
- **LLM-agnostic**: Not dependent on a specific LLM, allowing flexibility across different backends

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:07 PM EST.*
