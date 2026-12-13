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

All deployment is driven through an Ansible inventory file. Copy the provided example and configure four key variables:

| Variable | Purpose |
|---|---|
| `ansible_host` | Target hostname or IP |
| `ansible_user` | SSH user on target |
| `kanban_port` | UI/API listen port (default `8088`) |
| workspace paths | Git repo and artifact storage dirs |

```bash
cp inventory.example.yml inventory.yml
# Edit inventory.yml with your values
```

### API Surface

The server exposes three primary REST endpoints:

| Endpoint | Function |
|---|---|
| `/api/lint` | Server-side HTML/JS linting |
| `/api/git/init` | Initialize per-project Git repos |
| `/api/project/archive` | Archive completed projects |

### LLM Backend

The runner is **LLM-agnostic**. On first load, you enter one or more OpenAI-compatible endpoint URLs in the top bar of the Kanban UI. This means you can point it at:

- Cloud providers (OpenAI, Azure OpenAI, etc.)
- Local inference servers (Ollama, vLLM, llama.cpp)
- Any endpoint that implements the OpenAI chat completions API

No code changes are needed to swap backends — just update the URL in the UI.

### Task Decomposition Pipeline

Every work item flows through three enforced stages:

1. **Architect** — The AI generates a high-level design document.
2. **Gate** — A validation checkpoint reviews the architecture before any code is written.
3. **Atomic Dev Decomposition** — The design is broken into small, isolated units, each with its own unit test and sandbox QA pass.

This pipeline ensures that no implementation begins without architectural sign-off, and that every atomic task is independently verifiable.

---

## Deployment & Wiring

### Ansible Playbook

Deployment is a single command:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook handles:

- Provisioning the target host
- Setting up the web server on the configured `kanban_port`
- Initializing the application directory structure
- Configuring Git repositories for project state

### Port & Access

| Item | Value |
|---|---|
| Default port | `8088` |
| Access URL | `http://<ansible_host>:8088` |
| Protocol | HTTP (REST API + browser UI) |

The port is configurable via `kanban_port` in the inventory. No reverse proxy is required for homelab use, though one can be added if TLS termination is needed.

### State Management

State is stored entirely in **per-project Git repositories** on the host filesystem. This means:

- No database to maintain or back up separately
- Full version history of all project artifacts
- Easy backup by copying the workspace directory
- Natural audit trail via Git log

### Post-Deploy Steps

1. Open `http://<ansible_host>:8088` in a browser.
2. Enter your LLM endpoint URL(s) in the top bar.
3. Create your first project — the Kanban board initializes automatically.
4. Use `/api/git/init` to set up version control for new projects.

### Hardware Telemetry Integration

For homelab hardware monitoring, the runner can coexist with metrics collection scripts (e.g., `metrics_ring.py`) that read GPU load, power draw via INA3221 sensors, and thermal zone temperatures from `/sys` filesystem paths. These are independent of the Kanban platform but useful for tracking resource utilization during AI task execution.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing to confirm the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow management method using boards and cards to track task states |
| **TDD** | Test-Driven Development — writing tests before (or alongside) implementation code |
| **LLM** | Large Language Model — AI model capable of text generation and reasoning |
| **REST** | Representational State Transfer — API style using standard HTTP methods |
| **Ansible** | Automation tool for configuring and deploying software across hosts |
| **QA** | Quality Assurance — systematic testing to verify correctness |
| **Sandbox** | Isolated environment for running untrusted or test code safely |
| **Git** | Distributed version control system for tracking code and file changes |
| **INA3221** | I2C power monitor chip used to measure voltage and current on hardware rails |
| **GPU** | Graphics Processing Unit — specialized processor for parallel compute tasks |
| **I2C** | Inter-Integrated Circuit — low-speed serial bus for connecting sensors and chips |
| **TLS** | Transport Layer Security — protocol for encrypting network traffic (HTTPS) |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:17 AM EST.*
