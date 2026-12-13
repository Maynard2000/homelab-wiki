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

All deployment is driven by a single Ansible inventory file. Copy the provided example and fill in your target details:

```yaml
# inventory.yml
all:
  hosts:
    kanban-node:
      ansible_host: 192.168.1.50
      ansible_user: pi
      kanban_port: 8088
      workspace_path: /home/pi/ee-kanban
```

| Key | Purpose |
|-----|---------|
| `ansible_host` | IP or hostname of the deploy target |
| `ansible_user` | SSH user with sudo access |
| `kanban_port` | TCP port for the Kanban UI (default `8088`) |
| `workspace_path` | Root directory for project repos and state |

### API Endpoints

The server exposes three core REST endpoints:

| Endpoint | Function |
|----------|----------|
| `/api/lint` | Server-side HTML/JS linting of task output |
| `/api/git/init` | Initializes a per-project Git repository |
| `/api/project/archive` | Archives completed project state |

### LLM Backend

The runner is **LLM-agnostic**. On first load, you enter one or more OpenAI-compatible endpoint URLs in the top bar of the Kanban UI. This means you can point it at:

- Cloud providers (OpenAI, Azure OpenAI, etc.)
- Local inference servers (Ollama, vLLM, llama.cpp)
- Any reverse-proxied endpoint exposing the `/v1/chat/completions` interface

No API keys are hardcoded — they are entered at runtime through the browser UI.

---

## Deployment & Wiring

### Ansible Playbook

Deployment is a single-command operation:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook handles:

1. **Dependency installation** — installs runtime packages on the target host
2. **Workspace creation** — sets up the directory structure under `workspace_path`
3. **Service registration** — configures the application to listen on `kanban_port`
4. **Git initialization** — prepares the per-project repo scaffolding

### Port & Network

| Item | Detail |
|------|--------|
| Default port | `8088` (TCP) |
| Protocol | HTTP (REST + browser UI) |
| External deps | None (no DB, no message queue) |

The port is configurable via `kanban_port` in the inventory. Ensure the port is open on the target host's firewall.

### Post-Deploy Access

After the playbook completes:

1. Open `http://<ansible_host>:8088` in a browser
2. Enter your LLM endpoint URL(s) in the top bar
3. Create a new project — the board initializes with the Architect → Gate → Atomic Dev pipeline

### Hardware Telemetry Integration

For homelab deployments on edge hardware (e.g., NVIDIA Jetson AGX Orin), the runner can coexist with hardware monitoring stacks. The `metrics_ring.py` pattern used elsewhere in the homelab reads GPU load, INA3221 power rails, and thermal zone temperatures from `/sys` — these can be surfaced alongside Kanban task metrics if desired, though they are not required for core Kanban functionality.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase verifying the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **Kanban** | Visual workflow management method using cards on a board to track task state |
| **TDD** | Test-Driven Development — writing tests before (or alongside) implementation code |
| **LLM** | Large Language Model — AI model capable of text generation and reasoning |
| **REST** | Representational State Transfer — API style using standard HTTP methods |
| **Ansible** | Automation tool for provisioning and configuring servers via YAML playbooks |
| **Sandbox QA** | Isolated testing environment where code runs without affecting production state |
| **Architect → Gate → Atomic Dev** | Three-stage pipeline: design, validate, then decompose into small testable units |
| **OpenAI-compatible endpoint** | Any API server exposing a `/v1/chat/completions` interface matching OpenAI's format |
| **INA3221** | Texas Instruments power monitor IC used for per-rail current/voltage sensing |
| **AGX Orin** | NVIDIA Jetson AGX Orin — embedded ARM SoC module for edge AI workloads |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:38 AM EST.*
