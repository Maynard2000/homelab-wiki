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

### LLM Endpoint Configuration

The runner is **LLM-agnostic**. On first launch, open the Kanban UI and enter one or more OpenAI-compatible endpoint URLs in the top bar. This means you can point it at:

- Cloud APIs (OpenAI, Anthropic via proxy, etc.)
- Local inference servers (Ollama, vLLM, llama.cpp)
- Any endpoint that implements the OpenAI chat completions interface

No server-side config file changes are needed for LLM switching — it's all done through the browser UI.

### Server-Side API Components

The deploy target exposes several REST endpoints:

| Endpoint | Function |
|---|---|
| `/api/lint` | Server-side HTML/JS linting |
| `/api/git/init` | Initialize per-project Git repos |
| `/api/project/archive` | Archive completed projects |

These endpoints run on the same host as the Kanban UI and are managed as part of the single deployable unit.

### Task Decomposition Pipeline

Every task on the Kanban board flows through three enforced stages:

1. **Architect** — The AI generates a high-level design document for the task.
2. **Gate** — A validation checkpoint reviews the architecture before any code is written. This prevents premature implementation.
3. **Atomic Dev Decomposition** — The approved design is broken into small, isolated units. Each unit gets its own per-function unit test and behavioral sandbox QA rendered in an `<iframe>`.

This pipeline ensures that no code ships without passing both static (unit test) and behavioral (sandbox) validation.

---

## Deployment & Wiring

### Ansible-Driven Deploy

The entire platform is deployed via a single Ansible playbook:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook:
- SSHes into the target host using the credentials from `inventory.yml`
- Provisions the Kanban UI and API server
- Sets up per-project Git repository infrastructure
- Configures the web server on the specified `kanban_port`

### Port & Access

| Item | Detail |
|---|---|
| Default port | `8088` (configurable via `kanban_port`) |
| Access URL | `http://<ansible_host>:8088` |
| Protocol | HTTP / REST |

After deployment, open the URL in a browser and configure your LLM endpoint(s) in the top bar to begin using the platform.

### State Management

State is stored entirely in **per-project Git repositories** on the host filesystem. There is no external database, no message queue, and no container orchestration required. This makes the system:

- **Portable** — move the workspace directory and you move all state
- **Auditable** — full Git history of every task and code change
- **Simple** — no additional services to monitor or maintain

### Hardware Context

In the homelab, this platform can run on any Linux host. For edge/AI workloads that feed into the LLM pipeline, hosts like the **AGX Orin** (with Realtek RTL8822CE Wi-Fi and onboard GPU metrics via `/sys/devices/gpu.0/load` and INA3221 power monitoring) serve as local inference backends. The `metrics_ring.py` script on lab runners collects GPU utilization, power draw, and thermal data from sysfs — useful for monitoring inference capacity when the Kanban runner dispatches tasks to local models.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing to confirm the design meets specs |
| **PVT** | Production Validation Test — final phase ensuring the design works at production scale |
| **Kanban** | A visual board (columns of cards) for tracking work items through stages |
| **LLM** | Large Language Model — AI model that generates text/code (e.g., GPT, Llama) |
| **REST** | Representational State Transfer — standard API style using HTTP verbs |
| **Ansible** | Automation tool that configures servers via YAML playbooks over SSH |
| **Git** | Version control system that tracks changes to files with full history |
| **TDD** | Test-Driven Development — writing tests before code to enforce correctness |
| **Sandbox QA** | Isolated testing environment where code runs safely without side effects |
| **`<iframe>`** | HTML element that embeds one page inside another — used here for sandbox rendering |
| **AGX Orin** | NVIDIA embedded AI computer module used for edge inference workloads |
| **sysfs** | Linux virtual filesystem exposing kernel and hardware info at `/sys` |
| **INA3221** | Texas Instruments power monitor chip readable via I²C on some boards |
| **I²C** | Inter-Integrated Circuit — simple two-wire protocol for board-level sensor communication |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:34 AM EST.*
