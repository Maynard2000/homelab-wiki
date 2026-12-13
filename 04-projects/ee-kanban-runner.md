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

All deployment is driven through an Ansible inventory file. Copy the provided example and fill in your target host details:

```bash
cp inventory.example.yml inventory.yml
```

| Key | Purpose |
|-----|---------|
| `ansible_host` | Target hostname or IP |
| `ansible_user` | SSH user for deployment |
| `kanban_port` | Port for the Kanban UI (default `8088`) |
| Workspace paths | Filesystem locations for project repos |

### API Endpoints

The server exposes three core REST endpoints:

| Endpoint | Function |
|----------|----------|
| `/api/lint` | Server-side HTML/JS linting |
| `/api/git/init` | Initialize per-project Git repos |
| `/api/project/archive` | Archive completed projects |

### LLM Backend

The runner is **LLM-agnostic**. On first launch, navigate to `http://<ansible_host>:8088` and enter your OpenAI-compatible LLM endpoint URL(s) in the top bar. This means you can point it at:

- Cloud providers (OpenAI, Azure OpenAI, etc.)
- Local inference servers (Ollama, vLLM, llama.cpp servers)
- Any service exposing an OpenAI-compatible `/v1/chat/completions` API

No code changes are needed to swap backends — just update the URL in the UI.

### Task Decomposition Pipeline

Every task on the Kanban board flows through three mandatory stages:

1. **Architect** — The AI generates a high-level design document for the task.
2. **Gate** — A validation checkpoint reviews the architecture before any code is written. This prevents wasted implementation effort on flawed designs.
3. **Atomic Dev Decomposition** — The approved design is broken into small, isolated units. Each unit gets its own per-function unit test and behavioral sandbox QA via `<iframe>`, ensuring correctness at the atomic level before integration.

---

## Deployment & Wiring

### Ansible Playbook

Deployment is a single command:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook handles all server provisioning, file placement, and service startup on the target host. No manual steps are required beyond inventory configuration.

### Port & Access

| Item | Value |
|------|-------|
| Default port | `8088` |
| Access URL | `http://<ansible_host>:8088` |
| Protocol | HTTP / REST |

The port is configurable via the `kanban_port` key in your inventory file.

### State Management

State is stored entirely in **per-project Git repositories** on the host filesystem. This design choice means:

- No external database dependency
- Full version history for every project
- Easy backup via standard Git workflows
- Portability — copy the workspace directory to migrate

### Hardware Context

In the homelab, this platform runs alongside hardware test infrastructure. The `metrics_ring.py` component on lab-runner nodes collects GPU load, power draw (via INA3221 sensors), and thermal zone data from `/sys` filesystem paths, feeding real-time hardware telemetry into the workflow. This enables hardware validation tasks to be informed by live device metrics during EVT/DVT/PVT cycles.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design functionality |
| **DVT** | Design Validation Test — mid-phase testing with production-like materials |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **Kanban** | Visual workflow board with columns representing task stages |
| **TDD** | Test-Driven Development — writing tests before (or alongside) implementation |
| **LLM** | Large Language Model — AI model capable of text generation and reasoning |
| **REST** | Representational State Transfer — API style using HTTP verbs on URLs |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **QA** | Quality Assurance — systematic testing to verify correctness |
| **Sandbox** | Isolated environment for running untrusted or test code safely |
| **Git** | Distributed version control system for tracking code changes |
| **API** | Application Programming Interface — defined way for software components to communicate |
| **Gate** | A checkpoint that blocks progress until validation criteria are met |
| **Atomic** | Indivisible — a task unit small enough to be tested in isolation |
| **INA3221** | Texas Instruments power monitor IC used for current/voltage sensing |
| **GPU** | Graphics Processing Unit — parallel compute hardware used for AI inference |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:00 AM EST.*
