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

```bash
cp inventory.example.yml inventory.yml
```

Key inventory variables:

| Variable | Purpose |
|---|---|
| `ansible_host` | Target hostname or IP |
| `ansible_user` | SSH user for deployment |
| `kanban_port` | Port for the Kanban UI (default `8088`) |
| workspace paths | Filesystem locations for project repos |

### API Endpoints

The server exposes three core REST endpoints:

| Endpoint | Function |
|---|---|
| `/api/lint` | Server-side HTML/JS linting |
| `/api/git/init` | Initialize per-project Git repos |
| `/api/project/archive` | Archive completed projects |

### LLM Backend

The runner is **LLM-agnostic**. On first launch, navigate to `http://<ansible_host>:8088` and enter your OpenAI-compatible LLM endpoint URL(s) in the top bar. This means you can point it at:

- Cloud providers (OpenAI, Azure OpenAI, etc.)
- Local inference servers (Ollama, vLLM, llama.cpp servers)
- Any endpoint that implements the OpenAI chat completions API

No code changes are needed to swap backends — just update the URL in the UI.

### Task Decomposition Pipeline

Every work item flows through three enforced stages:

1. **Architect** produces a high-level design document
2. **Gate** validates the design before any code is written
3. **Atomic Dev Decomposition** splits the design into isolated, individually testable units

Each atomic unit must pass **per-function unit tests** and a **behavioral sandbox QA** check rendered in an `<iframe>` before it can be promoted. This ensures hardware-adjacent code (test harnesses, measurement scripts, firmware stubs) is verified in isolation.

---

## Deployment & Wiring

### Ansible Playbook

Deployment is a single command:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook handles all server provisioning, file placement, and service startup on the target host. No manual steps are required beyond setting up the inventory file.

### Port & Access

| Item | Detail |
|---|---|
| Default port | `8088` (configurable via `kanban_port`) |
| Access URL | `http://<ansible_host>:8088` |
| Protocol | HTTP / REST |

### State Management

State is stored entirely in **per-project Git repositories** on the host filesystem. This means:

- No external database to maintain or back up separately
- Full version history for every project and task
- Git-native rollback and audit trails
- Projects can be archived via `/api/project/archive` without losing history

### Hardware Telemetry Integration

The homelab's metrics collection (`metrics_ring.py`) can feed GPU load, power draw (via INA3221 sensors), and thermal zone data into dashboards alongside the Kanban board. This is useful for tracking compute utilization during AI-assisted development sprints, especially on edge devices like the AGX Orin where power and thermal headroom matter.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design functionality |
| **DVT** | Design Validation Test — mid-phase confirming the design meets spec under real conditions |
| **PVT** | Production Validation Test — final phase validating the design at production scale |
| **Kanban** | Visual workflow management method using boards and cards to track task state |
| **TDD** | Test-Driven Development — writing tests before (or alongside) implementation code |
| **LLM** | Large Language Model — AI model capable of generating and reasoning about code/text |
| **REST** | Representational State Transfer — API style using standard HTTP methods |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **QA** | Quality Assurance — systematic testing to verify correctness before release |
| **Sandbox** | Isolated environment where code runs safely without affecting production systems |
| **Git** | Distributed version control system for tracking code and file changes |
| **INA3221** | Texas Instruments power monitor IC used for measuring voltage/current on boards |
| **AGX Orin** | NVIDIA embedded edge-AI computer module used in the homelab |
| **Ollama** | Local LLM inference server that exposes an OpenAI-compatible API |
| **vLLM** | High-throughput LLM inference engine, also OpenAI-compatible |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:04 PM EST.*
