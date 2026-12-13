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

All deployment is driven by a single Ansible inventory file. Copy the provided example and fill in your target details:

```bash
cp inventory.example.yml inventory.yml
```

| Key | Purpose |
|-----|---------|
| `ansible_host` | Target hostname or IP |
| `ansible_user` | SSH user on target |
| `kanban_port` | Port for the Kanban UI (default `8088`) |
| workspace paths | Filesystem locations for project repos |

### API Endpoints

The server exposes three core REST endpoints:

| Endpoint | Function |
|----------|----------|
| `/api/lint` | Server-side HTML/JS linting |
| `/api/git/init` | Initialize per-project Git repos |
| `/api/project/archive` | Archive completed projects |

### LLM Backend

The runner is **LLM-agnostic**. On first launch, open the Kanban UI and enter one or more OpenAI-compatible endpoint URLs in the top bar. This means you can point it at:

- Cloud providers (OpenAI, Azure OpenAI, etc.)
- Local inference servers (Ollama, vLLM, llama.cpp)
- Any proxy that speaks the OpenAI chat completions API

No code changes are needed to swap backends — just update the URL in the UI.

### Task Decomposition Pipeline

Every work item flows through three mandatory stages:

1. **Architect** — The AI generates a high-level design document.
2. **Gate** — A validation checkpoint reviews the architecture before any code is written.
3. **Atomic Dev Decomposition** — The design is broken into small, isolated units, each with its own unit test suite.

This pipeline ensures that no implementation begins without architectural sign-off, and that every atomic task is independently testable.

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
| Protocol | HTTP (REST + UI) |

After deployment, open the URL in a browser and configure your LLM endpoint(s) via the top bar.

### State Management

State is stored entirely in **per-project Git repositories** on the host filesystem. This means:

- No database to maintain or back up separately.
- Full version history of all project artifacts.
- Easy archival via the `/api/project/archive` endpoint.
- Portability — the workspace directory can be backed up or migrated as a whole.

### Hardware Telemetry Integration

For homelab hardware nodes (e.g., AGX Orin), the platform can coexist with existing metrics collection. The `metrics_ring.py` script on lab runners reads GPU load, power draw (via INA3221 sensors), and thermal zone data from `/sys` filesystem paths, providing hardware-level observability alongside the Kanban workflow.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase confirming the design meets specifications |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow management method using boards and cards to track task state |
| **LLM** | Large Language Model — AI model capable of text generation and reasoning |
| **REST** | Representational State Transfer — API style using standard HTTP methods |
| **TDD** | Test-Driven Development — practice of writing tests before implementation |
| **QA** | Quality Assurance — systematic process to verify correctness |
| **Git** | Distributed version control system for tracking code changes |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **AGX Orin** | NVIDIA Jetson AGX Orin — embedded ARM-based AI computing module |
| **INA3221** | Texas Instruments power monitor IC used for current/voltage sensing |
| **Sandbox** | Isolated environment for safely running and testing code |
| **Atomic Dev** | A single, indivisible unit of development work with its own test |
| **Gate** | A checkpoint that must be passed before proceeding to the next phase |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:56 AM EST.*
