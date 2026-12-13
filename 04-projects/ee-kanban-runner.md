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

The entire deployment is driven by a single Ansible inventory file. Copy the provided example and fill in your target host details:

```bash
cp inventory.example.yml inventory.yml
```

Key inventory variables:

| Variable | Purpose |
|---|---|
| `ansible_host` | Target hostname or IP address |
| `ansible_user` | SSH user for deployment |
| `kanban_port` | Port for the Kanban UI (default `8088`) |
| workspace paths | Filesystem locations for project repos |

### API Endpoints

The server exposes three core REST endpoints:

- **`/api/lint`** — Server-side HTML/JS linter. Validates front-end code before it reaches the browser sandbox, catching syntax and structural errors early.
- **`/api/git/init`** — Initializes a per-project Git repository on the host. Each Kanban project gets its own isolated repo, keeping version history clean and independent.
- **`/api/project/archive`** — Archives completed projects, moving them out of the active board while preserving their Git history for audit and traceability.

### LLM Backend

The runner is **LLM-agnostic**. On first launch, you enter one or more OpenAI-compatible endpoint URLs in the top bar of the Kanban UI. This means you can point it at:

- Cloud-hosted models (OpenAI, Azure OpenAI, etc.)
- Self-hosted inference servers (Ollama, vLLM, etc.)
- Any endpoint that implements the OpenAI chat completions API contract

No code changes are needed to swap backends — just update the URL in the UI.

### Task Decomposition Pipeline

Every task on the Kanban board flows through three enforced stages:

1. **Architect** — The AI generates a high-level design document and component breakdown.
2. **Gate** — A validation checkpoint reviews the architecture for completeness and correctness. Implementation does not begin until this gate passes.
3. **Atomic Dev Decomposition** — The approved architecture is broken into small, isolated development units. Each unit is independently testable.

After decomposition, each atomic task runs:

- **Per-function unit tests** — Standard TDD-style tests targeting individual functions.
- **Behavioral sandbox QA** — An `<iframe>`-rendered sandbox that exercises the code in an isolated browser context, verifying runtime behavior beyond what unit tests catch.

---

## Deployment & Wiring

### Ansible Playbook

Deployment is a single command:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook handles all server provisioning, file placement, and service startup on the target host. No manual steps are required beyond setting up the inventory file.

### Port & Access

| Item | Detail |
|---|---|
| Default port | `8088` (configurable via `kanban_port`) |
| Access URL | `http://<ansible_host>:8088` |
| Protocol | HTTP / REST |

After deployment, open the URL in a browser and configure your LLM endpoint(s) in the top bar to begin using the board.

### State & Persistence

All project state is stored in **per-project Git repositories** on the host filesystem. This means:

- No database server to manage or back up separately.
- Full version history is preserved by default via Git.
- Backups are as simple as copying the workspace directories.
- Archiving (`/api/project/archive`) moves completed projects while keeping their history intact.

### Hardware Context

The platform is designed to run on standard Linux hosts in the homelab. It does not require GPU passthrough or specialized hardware — the AI inference is delegated to whatever LLM endpoint you configure. However, the broader homelab infrastructure (e.g., AGX Orin nodes with Realtek RTL8822CE wireless, INA3221 power monitoring via `metrics_ring.py`) provides the surrounding telemetry and hardware validation context that the Kanban board's EVT/DVT/PVT workflow tracks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify core design functionality |
| **DVT** | Design Validation Test — mid-phase testing to confirm the design meets specifications under real conditions |
| **PVT** | Production Validation Test — final phase validating that the design can be manufactured at scale |
| **TDD** | Test-Driven Development — a workflow where tests are written before (or alongside) code to enforce correctness |
| **LLM** | Large Language Model — an AI model (e.g., GPT, Llama) capable of generating and reasoning about text/code |
| **REST** | Representational State Transfer — a standard API style using HTTP methods (GET, POST, etc.) |
| **QA** | Quality Assurance — systematic testing to verify software behavior meets requirements |
| **Kanban** | A visual task management board with columns representing workflow stages |
| **Ansible** | An automation tool that provisions and configures servers using YAML-based playbooks |
| **iframe** | An HTML element that embeds one document inside another, used here for isolated sandbox testing |
| **AGX Orin** | NVIDIA Jetson AGX Orin — a compact edge-computing board used in the homelab for hardware workloads |
| **INA3221** | A Texas Instruments power monitor IC that reports voltage/current over I²C, used in hardware telemetry |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:03 AM EST.*
