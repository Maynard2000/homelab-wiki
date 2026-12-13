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

All deployment targets are defined in an Ansible inventory file. Copy the provided example and fill in your host details:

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

| Parameter | Purpose |
|---|---|
| `ansible_host` | Target IP or hostname |
| `ansible_user` | SSH user for deployment |
| `kanban_port` | HTTP port for the UI |
| `workspace_path` | Root for project repos |

### LLM Endpoint Configuration

The runner is **LLM-agnostic**. On first launch, open the Kanban UI and enter one or more OpenAI-compatible endpoint URLs in the top bar. This means you can point it at:

- Cloud APIs (OpenAI, Anthropic via proxy, etc.)
- Local inference servers (Ollama, vLLM, llama.cpp)
- Any endpoint that implements the OpenAI chat completions interface

No config file editing is needed for LLM selection — it is a runtime UI setting.

### Server-Side API Components

| Endpoint | Function |
|---|---|
| `/api/lint` | Server-side HTML/JS linting |
| `/api/git/init` | Initialize per-project Git repos |
| `/api/project/archive` | Archive completed projects |

These endpoints run on the same host and port as the Kanban UI (`:8088` by default). The linter catches HTML/JS issues before code reaches the sandbox QA stage. Git initialization creates isolated repositories per project, keeping hardware validation workstreams cleanly separated.

### Task Decomposition Pipeline

The three-stage pipeline enforces discipline:

1. **Architect** produces a high-level design document for the task.
2. **Gate** validates that the design is sound before any code is written — this is a hard checkpoint.
3. **Atomic Dev Decomposition** splits the validated design into small, individually testable units. Each unit gets its own per-function unit test and behavioral sandbox QA via `<iframe>`.

This mirrors hardware validation philosophy: you don't build the next board revision until the current one passes validation.

---

## Deployment & Wiring

### Ansible Playbook Deployment

Deployment is a single command:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook:

1. Connects to the target host via SSH using the credentials in `inventory.yml`.
2. Creates the workspace directory structure at `workspace_path`.
3. Deploys the Kanban application and API server.
4. Binds the service to `kanban_port` (default `8088`).

### Port & Network

| Item | Value |
|---|---|
| Default port | `8088` |
| Protocol | HTTP (REST + UI) |
| Access URL | `http://<ansible_host>:8088` |

The port is configurable via `kanban_port` in the inventory. No reverse proxy is required for homelab use, though one can be placed in front for TLS termination.

### Post-Deploy Steps

1. Open `http://<ansible_host>:8088` in a browser.
2. Enter your LLM endpoint URL(s) in the top bar of the Kanban UI.
3. Create your first project — the system will initialize a Git repo via `/api/git/init`.
4. Begin tasks through the Architect → Gate → Atomic Dev pipeline.

### State & Persistence

All project state is stored in per-project Git repositories on the host filesystem under `workspace_path`. This means:

- **No database** to manage or back up separately.
- **Git history** provides full audit trail of task evolution.
- **Archiving** via `/api/project/archive` moves completed projects out of active view while preserving history.

Backups are as simple as copying the `workspace_path` directory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify core design functionality |
| **DVT** | Design Validation Test — mid-phase testing with production-like components |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **Kanban** | Visual workflow management method using boards, columns, and cards to track task state |
| **LLM** | Large Language Model — AI model capable of text generation and reasoning |
| **REST** | Representational State Transfer — API style using standard HTTP methods |
| **QA** | Quality Assurance — systematic process of verifying code correctness |
| **Sandbox** | Isolated execution environment where code runs safely without affecting the host |
| **TDD** | Test-Driven Development — practice of writing tests before (or alongside) implementation code |
| **Ansible** | Automation tool that provisions and configures hosts via YAML playbooks over SSH |
| **Git** | Distributed version control system for tracking changes in source code |
| **iframe** | HTML element that embeds one document inside another, used here for sandbox QA rendering |
| **Linting** | Automated analysis of source code to flag errors and style issues before execution |
| **OpenAI-compatible endpoint** | Any API server implementing the OpenAI chat completions interface, enabling model portability |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:17 AM EST.*
