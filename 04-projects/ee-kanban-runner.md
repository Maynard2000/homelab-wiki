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

All deployment is driven by an Ansible inventory file. Copy the provided example and fill in your target host details:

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

The runner is **LLM-agnostic**. After deployment, open the Kanban UI and enter one or more OpenAI-compatible endpoint URLs in the top bar. This means you can point it at:

- Cloud providers (OpenAI, Azure OpenAI, etc.)
- Local inference servers (Ollama, vLLM, llama.cpp server)
- Any gateway that exposes an OpenAI-compatible `/v1/chat/completions` API

No code changes or config file edits are needed to swap backends — the endpoint is set at runtime through the browser UI.

### Server-Side API Components

The deployed application exposes three core REST endpoints:

| Endpoint | Function |
|---|---|
| `/api/lint` | Server-side HTML/JS linting of generated code |
| `/api/git/init` | Initializes a per-project Git repository |
| `/api/project/archive` | Archives completed projects |

The lint endpoint is significant: it catches syntax and structural errors in AI-generated code **before** the code reaches the sandbox QA stage, reducing wasted inference cycles on malformed output.

### State Management

State is stored entirely in **per-project Git repositories** on the host filesystem. This design choice means:

- No database server to maintain or back up separately
- Full version history of every task and code artifact
- Easy backup — just copy the workspace directory
- Natural audit trail for compliance in hardware validation workflows

---

## Deployment & Wiring

### Ansible Playbook

Deployment is a single command:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook handles all provisioning on the target host — installing dependencies, setting up the application, and configuring the service. The target host must be reachable via SSH by the specified `ansible_user`.

### Network & Ports

| Item | Detail |
|---|---|
| Default port | `8088` (configurable via `kanban_port`) |
| Protocol | HTTP (REST API + browser UI) |
| Access URL | `http://<ansible_host>:8088` |

Ensure the target host's firewall allows inbound TCP on the configured `kanban_port`. If running behind a reverse proxy, forward the port accordingly.

### Post-Deploy Steps

1. Open `http://<ansible_host>:8088` in a browser.
2. Enter your LLM endpoint URL(s) in the top bar of the Kanban UI.
3. Create your first project — the system will initialize a Git repo via `/api/git/init` automatically.

### Hardware Telemetry Integration

For homelab deployments on hardware with onboard sensors (e.g., NVIDIA Jetson-class boards), the metrics collection scripts in `lab-runner/metrics_ring.py` can read GPU load, power draw via INA3221 sensors, and thermal zone temperatures from standard Linux sysfs paths (`/sys/class/thermal/`, `/sys/class/drm/`, `/sys/bus/i2c/drivers/ina3221/`). This allows the Kanban board to coexist with infrastructure monitoring on the same host.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify core electronics work |
| **DVT** | Design Validation Test — mid-phase verifying the design meets specs under real conditions |
| **PVT** | Production Validation Test — final phase confirming the design is ready for mass manufacturing |
| **Kanban** | Visual task management board with columns representing workflow stages |
| **TDD** | Test-Driven Development — writing tests before (or alongside) code to enforce correctness |
| **LLM** | Large Language Model — AI model capable of generating code, text, and reasoning |
| **REST** | Representational State Transfer — standard API style using HTTP verbs (GET, POST, etc.) |
| **Ansible** | Automation tool that configures remote servers via YAML playbooks over SSH |
| **QA** | Quality Assurance — automated checks that code behaves correctly before promotion |
| **Sandbox** | Isolated environment where code runs safely without affecting the host system |
| **sysfs** | Linux virtual filesystem exposing kernel and hardware device information |
| **INA3221** | A current/power monitor IC commonly found on development boards like Jetson |
| **GPU** | Graphics Processing Unit — parallel compute chip used for AI inference and graphics |
| **PCIe** | Peripheral Component Interconnect Express — high-speed bus for internal hardware |
| **MAC** | Media Access Control — unique hardware address assigned to a network interface |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:03 PM EST.*
