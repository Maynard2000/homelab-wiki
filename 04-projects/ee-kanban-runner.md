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
| `kanban_port` | Port for the Kanban UI (default `8088`) |
| workspace paths | Filesystem locations for project repos |

```bash
cp inventory.example.yml inventory.yml
# Edit inventory.yml with your values
```

### API Endpoints

The server exposes three primary REST endpoints:

| Endpoint | Function |
|---|---|
| `/api/lint` | Server-side HTML/JS linting |
| `/api/git/init` | Initialize per-project Git repos |
| `/api/project/archive` | Archive completed projects |

### LLM Backend

The runner is **LLM-agnostic**. On first launch, open the Kanban UI and enter one or more OpenAI-compatible endpoint URLs in the top bar. This means you can point it at:

- Cloud providers (OpenAI, Anthropic via proxy, etc.)
- Local inference servers (Ollama, vLLM, llama.cpp)
- Any endpoint that implements the OpenAI chat completions API

No code changes are needed to swap backends — the URL is a runtime configuration.

### Task Decomposition Pipeline

Every work item flows through three mandatory stages:

1. **Architect** — The AI generates a high-level design document for the task.
2. **Gate** — A validation checkpoint reviews the architecture before any code is written. This prevents wasted implementation effort on flawed designs.
3. **Atomic Dev Decomposition** — The approved design is broken into small, isolated units. Each unit gets its own **per-function unit test** and passes through a **behavioral sandbox QA** layer (rendered in an `<iframe>`) before it can be promoted.

This pipeline enforces test-driven discipline on hardware-adjacent software work, ensuring that nothing ships without passing both static and behavioral checks.

---

## Deployment & Wiring

### Ansible Playbook

Deployment is a single command:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook handles all server provisioning on the target host. No manual setup steps are required beyond having SSH access and Ansible installed on your control node.

### Port & Access

| Item | Value |
|---|---|
| Default port | `8088` (configurable via `kanban_port`) |
| Access URL | `http://<ansible_host>:8088` |
| Protocol | HTTP / REST |

After deployment, open the URL in a browser, enter your LLM endpoint URL(s) in the top bar, and the board is ready for use.

### State Management

State is stored entirely in **per-project Git repositories** on the host filesystem. This means:

- No database server to maintain
- Full version history for free via Git
- Projects can be archived via `/api/project/archive`
- Workspace paths are set in the inventory file

### Hardware Telemetry Integration

The homelab infrastructure includes hardware monitoring hooks (via `metrics_ring.py`) that read GPU load, power draw (INA3221 sensors), and thermal zone data from Linux sysfs paths. These can feed into the Kanban board's hardware validation workflows, particularly during DVT and PVT phases where thermal and power characteristics are critical acceptance criteria.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing to confirm the design meets specs |
| **PVT** | Production Validation Test — final phase ensuring the design works at production scale |
| **Kanban** | Visual task management board with columns representing workflow stages |
| **TDD** | Test-Driven Development — writing tests before (or alongside) code to enforce correctness |
| **LLM** | Large Language Model — AI model capable of generating text/code (e.g., GPT, Llama) |
| **REST** | Representational State Transfer — standard API style using HTTP methods |
| **Ansible** | Automation tool that provisions and configures servers via YAML playbooks |
| **Git** | Distributed version control system for tracking code changes |
| **Sandbox QA** | Isolated testing environment where code runs without affecting production |
| **Architect → Gate → Atomic Dev** | Three-stage pipeline: design, validate design, then decompose into testable units |
| **OpenAI-compatible endpoint** | Any API server that accepts the same request format as OpenAI's chat API |
| **sysfs** | Linux virtual filesystem exposing kernel and hardware device information |
| **INA3221** | Hardware power monitor chip readable via I²C sensors on the homelab |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:22 AM EST.*
