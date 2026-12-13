# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform designed for EVT (Engineering Validation Test), DVT (Design Validation Test), and PVT (Production Validation Test) hardware development cycles. It combines a visual Kanban board with an autonomous AI task runner that follows a strict decomposition pipeline:

1. **Architect** — high-level design phase
2. **Gate** — validation checkpoint before implementation
3. **Atomic Dev Decomposition** — breaks work into isolated, testable units

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic — it accepts any OpenAI-compatible endpoint, making it portable across cloud and local inference backends.

### High-Level Architecture

```
┌─────────────────────────────────────────────┐
│  Browser (Kanban UI on :8088)              │
│  - Board view, task cards, sandbox QA      │
└────────────────┬────────────────────────────┘
                 │ HTTP/REST
┌────────────────▼────────────────────────────┐
│  Deploy Target (Ansible-managed host)       │
│  - /api/lint   (server-side HTML/JS lint)  │
│  - /api/git/init (per-project git repos)   │
│  - /api/project/archive (archiving)        │
│  - LLM endpoint (user-configured)          │
└─────────────────────────────────────────────┘
```

The platform runs as a single deployable unit on any Linux host reachable via Ansible. No external database or message queue is required — state lives in per-project Git repositories on the host filesystem.

---

## Configuration & Components

### Inventory Configuration

All host-specific settings are defined in `inventory.yml` (copied from `inventory.example.yml`):

| Key | Purpose |
|-----|---------|
| `ansible_host` | Target hostname or IP |
| `ansible_user` | SSH user for deployment |
| `kanban_port` | Web UI port (default `8088`) |
| workspace paths | Storage for git repos & artifacts |

### Core API Components

| Component | Endpoint | Role |
|-----------|----------|------|
| HTML/JS Linter | `/api/lint` | Server-side validation of generated code |
| Git Init | `/api/git/init` | Creates per-project Git repositories |
| Project Archive | `/api/project/archive` | Archives completed projects |

### LLM Integration

The top bar of the Kanban UI accepts one or more **OpenAI-compatible LLM endpoint URLs**. This means the system works with:

- Cloud providers (OpenAI, Anthropic via proxy, etc.)
- Local inference (Ollama, vLLM, llama.cpp servers)
- Any API that conforms to the OpenAI chat completions schema

### Hardware Telemetry Integration

The `metrics_ring.py` component in the lab-runner collects hardware metrics from the target node:

- **GPU utilization** — reads `/sys/devices/gpu.0/load` or Intel DRM frequency scaling (`gt_cur_freq_mhz` / `gt_max_freq_mhz`)
- **Power draw** — reads INA3221 I²C power monitors via `/sys/bus/i2c/drivers/ina3221/`
- **Thermal data** — reads `/sys/class/thermal/thermal_zone*/temp`

This telemetry feeds back into the Kanban board, allowing hardware validation tasks to be gated on real thermal/power conditions.

### Hardware Node Example (AGX Orin)

The `agx-orin.yaml` hardware inventory file documents a Jetson-class node with:

| Interface | State | MAC Address |
|-----------|-------|-------------|
| `usb0` | down | `ee:3a:e8:68:a2:55` |
| `usb1` | down | `ee:3a:e8:68:a2:57` |
| `wlp1p1s0` | down | `ec:2e:98:ca:43:3f` |

The node includes a **Realtek RTL8822CE** 802.11ac PCIe wireless adapter (driver: `rtl88x2ce`) and was probed at `2026-12-06T10:08:34Z`.

---

## Deployment & Wiring

### Ansible-Driven Deployment

The entire stack deploys via a single Ansible playbook:

```bash
# 1. Configure
cp inventory.example.yml inventory.yml
# Edit: ansible_host, ansible_user, kanban_port, workspace paths

# 2. Deploy
ansible-playbook -i inventory.yml deploy.yml

# 3. Access
open http://<ansible_host>:8088
```

### Port & Network

| Service | Port | Protocol |
|---------|------|----------|
| Kanban Web UI | `8088` (configurable) | HTTP |
| LLM endpoints | User-defined | HTTPS |

The `kanban_port` variable in inventory controls the exposed port. The default `8088` avoids conflicts with common services (80, 443, 8080).

### Per-Project Git Repositories

Each project on the Kanban board gets its own Git repository initialized via `/api/git/init`. This provides:

- Version history for all generated code
- Rollback capability if AI-generated code fails QA
- Archival snapshots via `/api/project/archive`

### Workflow Lifecycle

1. **Initial Design** — AI generates design concepts via configured LLM
2. **Simulation** — Tests run against the design
3. **Optimization** — AI refines based on simulation results
4. **Feedback** — Stakeholder review, AI incorporates feedback
5. **Final Design** — Code passes lint, unit tests, and sandbox QA; project is archived

### Systemd & Service Management

The deployment is managed through Ansible's `deploy.yml` playbook, which handles service installation and startup on the target host. The Kanban server runs as a persistent service bound to the configured port.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Acronym/Term | Definition |
|--------------|------------|
| **EVT** | Engineering Validation Test — early hardware build phase to verify design feasibility |
| **DVT** | Design Validation Test — mid-phase verifying the design meets specifications |
| **PVT** | Production Validation Test — final phase confirming manufacturing readiness |
| **Kanban** | Visual workflow management method using cards on a board (To Do → Doing → Done) |
| **TDD** | Test-Driven Development — writing tests before code to ensure correctness |
| **LLM** | Large Language Model — AI model capable of generating code/text (e.g., GPT-4) |
| **API** | Application Programming Interface — endpoints other software can call |
| **Git** | Distributed version control system for tracking code changes |
| **Ansible** | Automation tool that configures and deploys software over SSH |
| **AGX Orin** | NVIDIA Jetson AGX Orin — embedded AI compute module with GPU |
| **PCIe** | Peripheral Component Interconnect Express — high-speed expansion bus |
| **802.11ac** | Wi-Fi standard (Wi-Fi 5) offering up to ~1.3 Gbps |
| **I²C** | Inter-Integrated Circuit — low-speed serial bus for sensor communication |
| **INA3221** | Texas Instruments I²C power/energy monitor chip |
| **GPU** | Graphics Processing Unit — parallel compute hardware for AI/graphics |
| **DRM** | Direct Rendering Manager — Linux kernel subsystem for graphics |
| **QA** | Quality Assurance — systematic testing to catch defects |
| **Sandbox** | Isolated environment where code runs safely without affecting the host |
| **Lint** | Automated static analysis of code for errors/style issues |
| **RTL8822CE** | Realtek Wi-Fi chipset used in the

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:42 PM EST.*
