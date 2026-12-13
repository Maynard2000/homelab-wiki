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

All deployment is driven by a single Ansible inventory file. Copy the provided example and set four key variables:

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

- **`/api/lint`** — Server-side HTML/JS linter. Validates front-end code before it reaches the browser sandbox, catching syntax and structural errors early.
- **`/api/git/init`** — Initializes a per-project Git repository on the host. Each Kanban project maps to an isolated repo, keeping version history clean and portable.
- **`/api/project/archive`** — Archives completed projects. Moves finished work out of the active board while preserving full Git history.

### LLM Backend

The runner is **LLM-agnostic**. On first load, the top bar of the Kanban UI prompts for one or more OpenAI-compatible endpoint URLs. This means you can point it at:

- Cloud APIs (OpenAI, Anthropic via proxy, etc.)
- Local inference servers (Ollama, vLLM, llama.cpp)
- Any endpoint that implements the OpenAI chat completions interface

No code changes are needed to swap backends — just update the URL in the UI.

---

## Deployment & Wiring

### Ansible Playbook

The entire stack deploys with a single command:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

This playbook handles:

1. SSHing into the target host using credentials from `inventory.yml`
2. Installing runtime dependencies
3. Cloning or updating the application code
4. Starting the server on the configured `kanban_port`

### Port & Access

| Item | Detail |
|---|---|
| Default port | `8088` |
| Access URL | `http://<ansible_host>:8088` |
| Protocol | HTTP (REST + browser UI) |

No reverse proxy or TLS termination is baked in — place the service behind nginx or Caddy if external access is needed.

### State & Persistence

State is stored entirely in **per-project Git repositories** on the host filesystem. This means:

- **No database** to provision, back up, or migrate.
- **Full history** is preserved via Git — every task transition, code change, and test result is committed.
- **Portability** — copy the workspace directory to migrate the entire board to a new host.

### Quickstart Checklist

1. Copy `inventory.example.yml` → `inventory.yml`, set host/user/port/paths.
2. Run `ansible-playbook -i inventory.yml deploy.yml`.
3. Open `http://<ansible_host>:8088` in a browser.
4. Enter your OpenAI-compatible LLM endpoint URL in the top bar.
5. Create a project — the system initializes a Git repo and presents the Kanban board.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **EVT** | Engineering Validation Test — early hardware build phase to verify core design feasibility. |
| **DVT** | Design Validation Test — mid-phase testing to confirm the design meets all specifications. |
| **PVT** | Production Validation Test — final phase validating that the design can be manufactured at scale. |
| **Kanban** | A visual board (columns like "To Do," "In Progress," "Done") for tracking work items through a pipeline. |
| **TDD** | Test-Driven Development — writing tests before (or alongside) code to enforce correctness. |
| **LLM** | Large Language Model — an AI model (e.g., GPT, Llama) that generates text or code from prompts. |
| **REST** | Representational State Transfer — a standard way for software to communicate over HTTP using simple requests and responses. |
| **Ansible** | An automation tool that configures and deploys software across servers using simple YAML files. |
| **Playbook** | An Ansible file (`deploy.yml`) that describes the exact steps to deploy or configure a system. |
| **Inventory** | An Ansible file listing target hosts and connection details (hostname, user, port). |
| **Sandbox QA** | An isolated browser environment (`<iframe>`) where generated code runs safely without affecting the host system. |
| **Lint / Linter** | A tool that automatically checks source code for syntax errors, style issues, and potential bugs. |
| **OpenAI-compatible endpoint** | Any API server that accepts the same request format as OpenAI's API, enabling drop-in model swapping. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:37 AM EST.*
