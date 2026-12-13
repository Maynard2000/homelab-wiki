# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform built for hardware development cycles spanning EVT (Engineering Validation Test), DVT (Design Validation Test), and PVT (Production Validation Test) phases. It pairs a visual Kanban board with an autonomous AI task runner that enforces a strict three-stage decomposition pipeline:

1. **Architect** — high-level design phase
2. **Gate** — validation checkpoint before implementation begins
3. **Atomic Dev Decomposition** — breaks work into isolated, individually testable units

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic — it accepts any OpenAI-compatible endpoint, making it portable across cloud and local inference backends.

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

The platform runs as a single deployable unit on any Linux host reachable via Ansible. No external database or message queue is required — state lives in per-project Git repositories on the host filesystem.

---

## Configuration & Components

### Inventory Setup

All deployment is driven through an Ansible inventory file. Copy the provided example and fill in your target details:

```yaml
# inventory.yml
all:
  hosts:
    kanban-node:
      ansible_host: 192.168.1.50
      ansible_user: labadmin
      kanban_port: 8088
      workspace_path: /opt/ee-kanban
```

| Key | Purpose |
|-----|---------|
| `ansible_host` | Target machine IP or hostname |
| `ansible_user` | SSH user with deploy privileges |
| `kanban_port` | TCP port for the Kanban UI (default `8088`) |
| `workspace_path` | Root directory for per-project Git repos |

### API Endpoints

The server exposes three core REST endpoints:

| Endpoint | Function |
|----------|----------|
| `/api/lint` | Server-side HTML/JS linting of task output |
| `/api/git/init` | Initializes a new per-project Git repository |
| `/api/project/archive` | Archives a completed project |

### LLM Backend

The runner is **LLM-agnostic**. On first launch, you enter one or more OpenAI-compatible endpoint URLs in the top bar of the Kanban UI. This means you can point it at:

- Cloud providers (OpenAI, Azure OpenAI, etc.)
- Local inference servers (Ollama, vLLM, llama.cpp server)
- Any endpoint that implements the OpenAI chat completions API

No server-side configuration file is needed for the LLM — it's a runtime browser setting, keeping the deployment portable.

### Task Decomposition Pipeline

Every task on the board flows through three enforced stages:

1. **Architect** — The AI generates a high-level design document for the task.
2. **Gate** — A validation checkpoint. The task cannot proceed until the gate criteria are met. This prevents premature implementation.
3. **Atomic Dev Decomposition** — The design is broken into small, isolated units. Each unit gets its own per-function unit test and a behavioral sandbox QA check rendered in an `<iframe>` within the Kanban card.

This pipeline ensures that no code reaches the board's "Done" column without passing both unit-level and behavioral validation.

---

## Deployment & Wiring

### Ansible Playbook

Deployment is a single command:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook handles:

- Installing runtime dependencies on the target host
- Creating the workspace directory structure
- Initializing the web server on the configured `kanban_port`
- Setting up per-project Git repo scaffolding

### Port & Network

| Item | Value |
|------|-------|
| Default port | `8088` (TCP) |
| Protocol | HTTP (REST API + UI) |
| External deps | None (no DB, no message queue) |

The port is configurable via `kanban_port` in the inventory. Ensure the port is open on the target host's firewall and reachable from your browser.

### Quickstart Checklist

1. Copy `inventory.example.yml` → `inventory.yml`
2. Set `ansible_host`, `ansible_user`, `kanban_port`, and workspace paths
3. Run `ansible-playbook -i inventory.yml deploy.yml`
4. Open `http://<ansible_host>:8088` in a browser
5. Enter your OpenAI-compatible LLM endpoint URL(s) in the top bar
6. Create your first project — the board initializes a Git repo automatically via `/api/git/init`

### State & Persistence

All project state is stored in **per-project Git repositories** on the host filesystem under `workspace_path`. This means:

- Full version history is preserved automatically
- Projects can be archived via `/api/project/archive` without data loss
- Backup is as simple as copying the workspace directory
- No database migrations or schema management is needed

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing to confirm the design meets specifications |
| **PVT** | Production Validation Test — final phase validating the design at production scale |
| **Kanban** | Visual workflow management method using boards and cards to track task states |
| **LLM** | Large Language Model — AI model capable of generating and reasoning about text/code |
| **REST** | Representational State Transfer — API style using standard HTTP methods |
| **Git** | Distributed version control system for tracking code and file changes |
| **Ansible** | Automation tool for configuring and deploying software across hosts via YAML playbooks |
| **TDD** | Test-Driven Development — practice of writing tests before (or alongside) implementation |
| **QA** | Quality Assurance — systematic process of verifying code correctness and behavior |
| **Sandbox** | Isolated execution environment where code runs without affecting the host system |
| **OpenAI-compatible endpoint** | Any API server implementing the OpenAI chat completions interface, regardless of backend model |
| **Inventory** | Ansible configuration file defining target hosts and connection parameters |
| **Playbook** | Ansible YAML file containing a list of tasks/roles to execute on target hosts |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:23 AM EST.*
