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

All deployment is driven by a single Ansible inventory file. Copy the provided example and fill in your target host details:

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
| `ansible_user` | SSH user for deployment |
| `kanban_port` | HTTP port for the Kanban UI |
| `workspace_path` | Root directory for project repos |

### API Endpoints

The server exposes three core REST endpoints:

| Endpoint | Function |
|----------|----------|
| `/api/lint` | Server-side HTML/JS linting |
| `/api/git/init` | Initialize per-project Git repos |
| `/api/project/archive` | Archive completed projects |

### LLM Backend

The runner is **LLM-agnostic**. On first launch, you enter one or more OpenAI-compatible endpoint URLs in the top bar of the Kanban UI. This means you can point it at:

- Cloud providers (OpenAI, Azure OpenAI, etc.)
- Local inference servers (Ollama, vLLM, llama.cpp server)
- Any endpoint that implements the OpenAI chat completions API

No code changes are needed to swap backends — just update the URL in the UI.

### Task Decomposition Pipeline

Every work item on the Kanban board flows through three enforced stages:

1. **Architect** — The AI generates a high-level design document for the task.
2. **Gate** — A validation checkpoint reviews the architecture before any code is written. This prevents wasted implementation effort on flawed designs.
3. **Atomic Dev Decomposition** — The approved design is broken into small, isolated units. Each unit gets its own per-function unit test and behavioral sandbox QA rendered in an `<iframe>`.

This pipeline ensures that hardware-adjacent code (test harnesses, measurement scripts, firmware stubs) is validated incrementally rather than in large, untestable batches.

---

## Deployment & Wiring

### Ansible Playbook

Deployment is a single command:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook handles:

- Creating the workspace directory structure
- Initializing the web server on the configured `kanban_port`
- Setting up per-project Git repository scaffolding
- Configuring the `/api/lint`, `/api/git/init`, and `/api/project/archive` endpoints

### Port & Access

| Item | Value |
|------|-------|
| Default port | `8088` |
| Access URL | `http://<ansible_host>:8088` |
| Protocol | HTTP (REST + UI) |

After deployment, open the URL in a browser, enter your LLM endpoint URL(s) in the top bar, and the board is ready for use.

### State & Persistence

State is stored entirely in **per-project Git repositories** on the host filesystem under `workspace_path`. This means:

- No database to maintain or back up separately
- Full version history of every task and design decision
- Easy backup via standard Git remote push or filesystem snapshots
- Portability — copy the workspace directory to migrate between hosts

### Hardware Telemetry Integration

For homelab hardware monitoring, the platform can coexist with telemetry collectors like `metrics_ring.py`, which reads GPU load from `/sys/devices/gpu.0/load`, power draw via INA3221 I²C sensors, and thermal zone temperatures. This is useful when running the Kanban runner on edge hardware (e.g., NVIDIA AGX Orin) where you want both workflow management and real-time hardware observability on the same node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — early hardware build phase to verify core engineering feasibility |
| **DVT** | Design Validation Test — phase confirming the design meets specifications in realistic conditions |
| **PVT** | Production Validation Test — final phase validating the product at manufacturing scale |
| **Kanban** | Visual workflow management method using boards and cards to track work items through stages |
| **TDD** | Test-Driven Development — practice of writing tests before (or alongside) implementation code |
| **LLM** | Large Language Model — AI model capable of generating text/code (e.g., GPT, Llama) |
| **REST** | Representational State Transfer — API style using standard HTTP methods (GET, POST, etc.) |
| **QA** | Quality Assurance — systematic process of verifying code/product correctness |
| **I²C** | Inter-Integrated Circuit — low-speed serial bus used for sensor communication (e.g., INA3221 power monitor) |
| **AGX Orin** | NVIDIA Jetson AGX Orin — embedded edge AI computer with GPU, used in homelab hardware nodes |
| **Ansible** | Automation tool for configuring and deploying software across servers via YAML playbooks |
| **Sandbox QA** | Isolated testing environment (rendered in `<iframe>`) where code behavior is verified safely |
| **Gate** | A mandatory checkpoint in the pipeline that blocks progression until validation criteria are met |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:43 PM EST.*
