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

All deployment configuration flows through a single Ansible inventory file. Copy the provided example and set four key variables:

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

### Core API Endpoints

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

No API keys or model-specific configuration is baked into the platform — the user supplies endpoints at runtime.

### Task Decomposition Pipeline

Every work item on the Kanban board passes through three enforced stages:

1. **Architect** — The AI generates a high-level design document.
2. **Gate** — A validation checkpoint reviews the architecture before any code is written.
3. **Atomic Dev Decomposition** — The design is broken into small, isolated units, each with its own unit test and sandbox QA pass.

This pipeline ensures that no implementation begins without architectural sign-off, and no code is promoted without passing both unit-level and behavioral sandbox tests.

---

## Deployment & Wiring

### Ansible Playbook

Deployment is a single-command operation:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook handles all server provisioning on the target host. There is no manual setup required beyond having Ansible installed on your control node and SSH access to the target.

### Port & Access

| Item | Value |
|---|---|
| Default port | `8088` |
| Access URL | `http://<ansible_host>:8088` |
| Protocol | HTTP / REST |

The port is configurable via the `kanban_port` variable in your inventory file. Once deployed, open the URL in a browser, enter your LLM endpoint(s), and the board is ready for use.

### State Management

State is stored entirely in **per-project Git repositories** on the host filesystem. This means:

- No database to maintain or back up separately
- Full version history for free via Git
- Projects can be archived via `/api/project/archive` without data loss
- Workspace paths are set in the inventory file, giving you control over where data lives

### Hardware Telemetry Integration

The homelab infrastructure includes hardware monitoring hooks (visible in `lab-runner/metrics_ring.py`) that read GPU load, power draw via INA3221 sensors, and thermal zone temperatures from sysfs. These can feed into the Kanban board's QA layer for hardware-in-the-loop validation during DVT/PVT phases.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing to confirm the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturability at scale |
| **Kanban** | Visual workflow board with columns representing task stages |
| **TDD** | Test-Driven Development — writing tests before (or alongside) implementation code |
| **LLM** | Large Language Model — AI model capable of generating and reasoning about code/text |
| **REST** | Representational State Transfer — standard API style using HTTP methods |
| **Ansible** | Automation tool for configuring and deploying software over SSH |
| **Git** | Distributed version control system for tracking code changes |
| **Sandbox QA** | Isolated testing environment where code runs without affecting production |
| **sysfs** | Linux virtual filesystem exposing kernel and device information |
| **INA3221** | Texas Instruments power monitor IC used for current/voltage sensing |
| **Ollama** | Local LLM inference server supporting OpenAI-compatible API |
| **vLLM** | High-throughput LLM inference engine for local or cloud deployment |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:57 AM EST.*
