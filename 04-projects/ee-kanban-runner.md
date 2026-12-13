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

### Inventory Configuration

All host-specific settings are defined in `inventory.yml`, created by copying the provided `inventory.example.yml`. The key variables are:

| Variable | Purpose |
|---|---|
| `ansible_host` | Target hostname or IP address |
| `ansible_user` | SSH user for Ansible connection |
| `kanban_port` | Port for the Kanban UI (default `8088`) |
| Workspace paths | Filesystem locations for project repos |

### Core API Endpoints

The deployed application exposes three primary REST endpoints:

- **`/api/lint`** — Server-side HTML/JS linter that validates code quality before task promotion.
- **`/api/git/init`** — Initializes a per-project Git repository, giving each Kanban project its own version-controlled workspace.
- **`/api/project/archive`** — Archives completed projects, preserving history while clearing active board space.

### LLM Backend

The runner is **LLM-agnostic**. On first launch, you enter one or more OpenAI-compatible endpoint URLs in the top bar of the Kanban UI. This means you can point it at:

- Cloud providers (OpenAI, Azure OpenAI, etc.)
- Local inference servers (Ollama, vLLM, llama.cpp servers)
- Any service implementing the OpenAI chat completions API

No code changes are needed to switch backends — just update the URL in the UI.

### Task Lifecycle

Every task card on the board follows the Architect → Gate → Atomic Dev Decomposition pipeline. Once decomposed, each atomic unit must pass:

1. **Per-function unit tests** — isolated function-level validation.
2. **Behavioral sandbox QA** — an `<iframe>`-rendered sandbox that exercises the code in a controlled environment.

Only after both layers pass is the task eligible for promotion.

---

## Deployment & Wiring

### Ansible Playbook

Deployment is a single-command operation:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook handles all provisioning on the target host — installing dependencies, setting up the application directory structure, and starting the service.

### Port & Access

| Item | Detail |
|---|---|
| Default port | `8088` (configurable via `kanban_port`) |
| Access URL | `http://<ansible_host>:8088` |
| Protocol | HTTP (REST API + browser UI) |

After deployment, open the URL in a browser and configure your LLM endpoint(s) in the top bar to begin using the Kanban board.

### State Management

State persistence is entirely filesystem-based. Each project gets its own Git repository initialized via `/api/git/init`. This eliminates the need for PostgreSQL, Redis, or any external state store — simplifying both deployment and backup. To back up the system, archive the workspace directory and its contained Git repos.

### Quickstart Checklist

1. Copy `inventory.example.yml` → `inventory.yml`
2. Set `ansible_host`, `ansible_user`, `kanban_port`, and workspace paths
3. Run `ansible-playbook -i inventory.yml deploy.yml`
4. Open `http://<ansible_host>:8088`
5. Enter your OpenAI-compatible LLM endpoint URL(s) in the top bar
6. Create your first project and begin the Architect → Gate → Decomposition pipeline

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing to confirm the design meets specifications |
| **PVT** | Production Validation Test — final phase validating the design at production scale |
| **Kanban** | Visual task management board with columns representing workflow stages |
| **LLM** | Large Language Model — AI model (e.g., GPT, Llama) that generates or assists with code |
| **REST** | Representational State Transfer — standard API style using HTTP verbs (GET, POST, etc.) |
| **QA** | Quality Assurance — systematic testing to ensure code correctness |
| **Sandbox** | Isolated environment where code runs safely without affecting the host system |
| **iframe** | HTML element that embeds one page inside another, used here for sandbox rendering |
| **Ansible** | Automation tool that provisions and configures servers via YAML playbooks |
| **Git** | Distributed version control system for tracking code changes over time |
| **TDD** | Test-Driven Development — practice of writing tests before (or alongside) implementation code |
| **Atomic Dev** | Smallest possible unit of development work — one function or behavior, independently testable |
| **Gate** | A checkpoint in the pipeline where work must pass validation before proceeding to the next stage |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:23 PM EST.*
