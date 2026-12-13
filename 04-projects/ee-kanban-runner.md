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

The entire deployment is driven by a single Ansible inventory file. Copy the provided example and set four key variables:

| Variable | Purpose |
|---|---|
| `ansible_host` | Target hostname or IP |
| `ansible_user` | SSH user on target |
| `kanban_port` | HTTP port for the UI (default `8088`) |
| workspace paths | Filesystem locations for repos |

```bash
cp inventory.example.yml inventory.yml
# Edit inventory.yml with your values
```

### Core API Endpoints

The server exposes three primary REST endpoints:

- **`/api/lint`** — Server-side HTML/JS linter. Validates front-end code before it reaches the browser sandbox, catching syntax and structural errors early.
- **`/api/git/init`** — Initializes a per-project Git repository on the host. Each Kanban project gets its own isolated repo, keeping version history clean and independent.
- **`/api/project/archive`** — Archives completed projects, moving them out of the active board while preserving history.

### LLM Backend

The runner is **LLM-agnostic**. On first load, you enter one or more OpenAI-compatible endpoint URLs in the top bar of the Kanban UI. This means you can point it at:

- Cloud providers (OpenAI, Azure OpenAI, etc.)
- Local inference servers (Ollama, vLLM, llama.cpp servers)
- Any endpoint that implements the OpenAI chat completions API

No code changes are needed to swap backends — just update the URL in the UI.

### Task Decomposition Pipeline

Every task on the board flows through three mandatory stages:

1. **Architect** — The AI generates a high-level design document for the task.
2. **Gate** — A validation checkpoint reviews the architecture before any code is written. This prevents wasted implementation effort on flawed designs.
3. **Atomic Dev Decomposition** — The approved design is broken into small, isolated units. Each unit gets its own per-function unit test and a behavioral sandbox QA check rendered in an `<iframe>`.

This pipeline enforces test-driven development discipline on hardware-adjacent software work.

---

## Deployment & Wiring

### Ansible Playbook

Deployment is a single command:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook handles all server provisioning, file placement, and service startup on the target host. The playbook is designed to be idempotent — safe to re-run for updates.

### Port & Access

| Item | Value |
|---|---|
| Default port | `8088` (configurable via `kanban_port`) |
| Access URL | `http://<ansible_host>:8088` |
| Protocol | HTTP / REST |

After deployment, open the URL in a browser and configure your LLM endpoint(s) in the top bar to begin using the board.

### State & Persistence

State is stored entirely in **per-project Git repositories** on the host filesystem. This means:

- No database server to maintain
- Full version history for free via Git
- Easy backup — just copy the workspace directory
- Projects are isolated from each other by default

### Hardware Telemetry Integration

The homelab infrastructure includes hardware monitoring hooks (via `metrics_ring.py`) that read GPU load, power draw (INA3221 sensors), and thermal zone data from `/sys` filesystem paths. These can inform hardware validation decisions during EVT/DVT/PVT phases by providing real-time telemetry from test rigs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing to confirm the design meets specs |
| **PVT** | Production Validation Test — final phase ensuring manufacturing readiness |
| **Kanban** | Visual workflow management method using boards and cards to track task states |
| **LLM** | Large Language Model — AI model capable of text generation and reasoning |
| **REST** | Representational State Transfer — API style using standard HTTP methods |
| **TDD** | Test-Driven Development — practice of writing tests before (or alongside) code |
| **QA** | Quality Assurance — systematic process to verify correctness |
| **IaC** | Infrastructure as Code — managing servers via declarative config (e.g., Ansible) |
| **Ansible** | Automation tool that provisions and manages servers via YAML playbooks |
| **Sandbox** | Isolated environment for running/testing code without affecting the host |
| **Git** | Distributed version control system for tracking code changes |
| **Idempotent** | Safe to run multiple times without causing unintended side effects |
| **OpenAI-compatible** | Any API endpoint that implements the OpenAI chat completions interface |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:23 PM EST.*
