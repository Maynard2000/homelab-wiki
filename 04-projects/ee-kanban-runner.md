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

All deployment targets are defined in an Ansible inventory file. Copy the provided example and set the required variables:

```bash
cp inventory.example.yml inventory.yml
```

| Variable | Purpose |
|---|---|
| `ansible_host` | Target hostname or IP |
| `ansible_user` | SSH user on target |
| `kanban_port` | UI/API listen port (default `8088`) |
| workspace paths | Git repo and project storage dirs |

### Core API Endpoints

The server exposes three primary REST endpoints:

| Endpoint | Function |
|---|---|
| `/api/lint` | Server-side HTML/JS linting |
| `/api/git/init` | Initialize per-project Git repos |
| `/api/project/archive` | Archive completed projects |

### LLM Backend

The runner is **LLM-agnostic**. On first launch, open the Kanban UI and enter one or more OpenAI-compatible endpoint URLs in the top bar. This means you can point it at:

- Cloud providers (OpenAI, Azure OpenAI, etc.)
- Local inference servers (Ollama, vLLM, llama.cpp)
- Any server exposing an OpenAI-compatible `/v1/chat/completions` API

No code changes or environment variables are needed to switch backends — it is configured entirely from the browser UI.

### Task Decomposition Pipeline

Every work item flows through three enforced stages:

1. **Architect** — The AI generates a high-level design document for the task.
2. **Gate** — A validation checkpoint reviews the architecture before any code is written. This prevents wasted implementation effort on flawed designs.
3. **Atomic Dev Decomposition** — The approved design is broken into small, isolated units. Each unit gets its own **per-function unit test** and a **behavioral sandbox QA** check rendered in an `<iframe>`, providing visual confirmation that the code behaves correctly in isolation.

---

## Deployment & Wiring

### Ansible Playbook

Deployment is a single command:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook handles all provisioning on the target host — installing dependencies, setting up the web server, initializing the Git-backed state store, and starting the service.

### Port & Access

| Item | Value |
|---|---|
| Default port | `8088` |
| UI URL | `http://<ansible_host>:8088` |
| Protocol | HTTP / REST |

The port is configurable via the `kanban_port` variable in the inventory file. Once deployed, open the URL in any browser to access the Kanban board.

### State Management

State is stored in **per-project Git repositories** on the host filesystem. This design choice means:

- **No external database** to provision or maintain.
- **Version history** is inherent — every task state change is a Git commit.
- **Portability** — the entire project state can be backed up or migrated by copying the workspace directory.

### Hardware Telemetry Integration

For homelab hardware monitoring, the platform can coexist with telemetry scripts that read from Linux sysfs interfaces. For example, GPU load and power metrics are collected via:

- `/sys/devices/gpu.0/load` (Intel/AMD GPU load)
- `/sys/class/drm/card*/gt_cur_freq_mhz` (DRM frequency stats)
- `/sys/class/thermal/thermal_zone*/temp` (thermal sensors)
- INA3221 I2C power monitors (`/sys/bus/i2c/drivers/ina3221/`)

These are read by companion metrics scripts (e.g., `metrics_ring.py`) and can feed into dashboards alongside the Kanban board.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase testing to confirm the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturability at scale |
| **LLM** | Large Language Model — AI model capable of generating and reasoning about code/text |
| **REST** | Representational State Transfer — API style using standard HTTP methods |
| **Kanban** | Visual workflow management method using boards, columns, and cards |
| **TDD** | Test-Driven Development — practice of writing tests before (or alongside) code |
| **QA** | Quality Assurance — systematic process of verifying correctness |
| **Sandbox** | Isolated environment for running/testing code without affecting the host |
| **Ansible** | Automation tool for provisioning and managing servers via YAML playbooks |
| **sysfs** | Linux virtual filesystem exposing kernel and device information |
| **I2C** | Inter-Integrated Circuit — low-speed serial bus used for sensor communication |
| **DRM** | Direct Rendering Manager — Linux kernel subsystem for GPU/display management |
| **GPU** | Graphics Processing Unit — specialized processor for parallel compute/rendering |
| **API** | Application Programming Interface — defined way for programs to communicate |
| **OpenAI-compatible** | Any LLM server implementing the OpenAI chat completions API format |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:42 AM EST.*
