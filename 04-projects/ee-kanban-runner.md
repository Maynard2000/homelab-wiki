# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform built for hardware development cycles spanning EVT (Engineering Validation Test), DVT (Design Validation Test), and PVT (Production Validation Test) phases. It pairs a visual Kanban board with an autonomous AI task runner that enforces a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the LLM reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before any implementation work begins.
3. **Atomic Dev Decomposition** — Breaks approved work into isolated, individually testable units.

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

The platform runs as a single deployable unit on any Linux host reachable via Ansible. No external database or message queue is required; state is stored in per-project Git repositories on the host filesystem. This keeps the footprint minimal and eliminates infrastructure dependencies.

## Configuration & Components

### Inventory Setup

Configuration begins with an Ansible inventory file. Copy the provided example and set the required variables:

```bash
cp inventory.example.yml inventory.yml
```

Key inventory variables:

| Variable | Purpose |
|---|---|
| `ansible_host` | Target hostname or IP address |
| `ansible_user` | SSH user for deployment |
| `kanban_port` | Port for the Kanban UI (default `8088`) |
| Workspace paths | Filesystem locations for project repos |

### API Endpoints

The server exposes three core REST endpoints:

- **`/api/lint`** — Server-side HTML/JS linter. Validates code quality before tasks are promoted, catching syntax and style issues without requiring a local toolchain on the developer's machine.
- **`/api/git/init`** — Initializes a per-project Git repository on the host. Each Kanban project gets its own isolated repo, keeping version history clean and project-scoped.
- **`/api/project/archive`** — Archives completed projects, moving them out of active view while preserving history.

### LLM Backend

The top bar of the Kanban UI accepts one or more OpenAI-compatible LLM endpoint URLs. This means you can point it at:

- Cloud APIs (OpenAI, Anthropic via proxy, etc.)
- Local inference servers (Ollama, vLLM, llama.cpp)
- Any endpoint that implements the OpenAI chat completions interface

No code changes are needed to switch backends — just update the URL in the UI.

### Hardware Telemetry Integration

For homelab deployments, the runner can coexist with hardware monitoring tooling. The `metrics_ring.py` pattern reads GPU load from `/sys/devices/gpu.0/load`, power draw via INA3221 I²C sensors, and thermal zone temperatures — all useful when running AI inference workloads alongside hardware validation tasks.

## Deployment & Wiring

### Ansible Playbook

Deployment is a single command:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook handles all provisioning: installing dependencies, setting up the web server, initializing the application directory structure, and starting the service. The target host needs only SSH access and a basic Linux environment.

### Port & Access

| Item | Detail |
|---|---|
| Default port | `8088` (configurable via `kanban_port`) |
| Access URL | `http://<ansible_host>:8088` |
| Protocol | HTTP/REST (no TLS by default) |

After deployment, open the URL in a browser, enter your LLM endpoint URL(s) in the top bar, and the board is ready for use.

### State Management

State lives entirely in per-project Git repositories on the host filesystem. This design choice means:

- **No database migrations** — Git handles versioning and history.
- **Easy backup** — Copy the workspace directory or push repos to a remote.
- **Auditability** — Every change is a commit with a timestamp and author.

### Operational Notes

The platform is designed for a homelab or small-team context. It runs as a single process on a single host. For production-scale deployments, you would front it with a reverse proxy for TLS and add authentication, but the core architecture remains unchanged.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing to confirm the design meets specifications |
| **PVT** | Production Validation Test — final phase validating the design at production scale |
| **Kanban** | Visual workflow management method using boards and cards to track task states |
| **LLM** | Large Language Model — AI model (e.g., GPT, Llama) used for task decomposition and code generation |
| **REST** | Representational State Transfer — API style using standard HTTP methods (GET, POST) |
| **TDD** | Test-Driven Development — practice of writing tests before (or alongside) implementation code |
| **Ansible** | Automation tool for software provisioning and configuration management |
| **I²C** | Inter-Integrated Circuit — low-speed serial bus used for sensor communication (e.g., INA3221 power monitors) |
| **Sandbox QA** | Isolated testing environment where generated code runs safely before promotion |
| **OpenAI-compatible** | Any API endpoint that implements the OpenAI chat completions interface, regardless of backend model |
| **Git** | Distributed version control system used here for per-project state and history |

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:02 PM EST.*
