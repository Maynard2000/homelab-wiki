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

All deployment targets are defined in an Ansible inventory file. Copy the provided example and configure:

| Key | Purpose |
|-----|---------|
| `ansible_host` | Target hostname or IP |
| `ansible_user` | SSH user for deployment |
| `kanban_port` | HTTP port for the Kanban UI |
| workspace paths | Filesystem locations for repos |

```bash
cp inventory.example.yml inventory.yml
# Edit inventory.yml with your values
```

### API Endpoints

The server exposes three core REST endpoints:

| Endpoint | Function |
|----------|----------|
| `/api/lint` | Server-side HTML/JS linting |
| `/api/git/init` | Initialize per-project Git repos |
| `/api/project/archive` | Archive completed projects |

### LLM Backend

The runner is **LLM-agnostic**. On first launch, navigate to `http://<ansible_host>:8088` and enter your OpenAI-compatible LLM endpoint URL(s) in the top bar. This means you can point it at:

- Cloud providers (OpenAI, Anthropic via proxy, etc.)
- Local inference servers (Ollama, vLLM, llama.cpp)
- Any endpoint implementing the OpenAI chat completions API

No code changes are needed to swap backends — just update the URL in the UI.

### Hardware Telemetry Integration

For homelab deployments on edge hardware (e.g., NVIDIA AGX Orin), the platform can consume metrics from local sensors. The `metrics_ring.py` collector reads:

- **GPU load** via `/sys/devices/gpu.0/load` or DRM frequency scaling
- **Power draw** via INA3221 I2C sensors (`/sys/bus/i2c/drivers/ina3221/`)
- **Thermal zones** via `/sys/class/thermal/thermal_zone*/temp`

This enables resource-aware task scheduling on constrained hardware.

---

## Deployment & Wiring

### Ansible Playbook

Deployment is a single command:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook:
1. SSHes into the target host using configured credentials
2. Provisions the application directory and workspace paths
3. Starts the Kanban server on the configured port (default `8088`)
4. Initializes the Git-backed state store

### Port & Network

| Service | Port | Protocol |
|---------|------|----------|
| Kanban UI + API | `8088` (default) | HTTP |

The port is configurable via `kanban_port` in the inventory. Ensure the port is reachable from your browser — no reverse proxy is required for homelab use, but you can place one in front for TLS termination.

### Per-Project Git Repos

Each Kanban project gets its own Git repository initialized via `/api/git/init`. This provides:

- **Version history** for all task decompositions and code artifacts
- **Branching** for experimental work within a project
- **Archival** via `/api/project/archive` when a project completes an EVT/DVT/PVT cycle

State is entirely filesystem-based — no PostgreSQL, Redis, or external store needed.

### Quickstart Summary

| Step | Action |
|------|--------|
| 1 | Copy `inventory.example.yml` → `inventory.yml` |
| 2 | Set `ansible_host`, `ansible_user`, `kanban_port`, paths |
| 3 | Run `ansible-playbook -i inventory.yml deploy.yml` |
| 4 | Open `http://<host>:8088`, enter LLM endpoint URL |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design intent |
| **DVT** | Design Validation Test — mid-phase confirming the design meets specs |
| **PVT** | Production Validation Test — final phase validating manufacturing readiness |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done) |
| **TDD** | Test-Driven Development — writing tests before implementation code |
| **LLM** | Large Language Model — AI model capable of text generation and reasoning |
| **REST** | Representational State Transfer — API style using HTTP verbs (GET, POST, etc.) |
| **Ansible** | Agentless automation tool that deploys software over SSH using YAML playbooks |
| **Git** | Distributed version control system for tracking code and file changes |
| **I2C** | Inter-Integrated Circuit — low-speed serial bus used for sensor communication |
| **INA3221** | Texas Instruments power monitor IC that measures voltage/current over I2C |
| **DRM** | Direct Rendering Manager — Linux kernel subsystem for GPU/display control |
| **AGX Orin** | NVIDIA Jetson AGX Orin — embedded ARM SoC for edge AI computing |
| **Sandbox QA** | Isolated execution environment (rendered in `<iframe>`) to test code safely |
| **OpenAI-compatible** | Any API endpoint implementing the OpenAI chat completions request/response format |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:43 PM EST.*
