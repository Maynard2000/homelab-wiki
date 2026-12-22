# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE [Kanban](/glossary#kanban) + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **[EVT](/glossary#evt)**, **[DVT](/glossary#dvt)**, and **[PVT](/glossary#pvt)** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the [LLM](/06-learning/how-rag-works) reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **[Atomic Dev](/glossary#atomic-dev) Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

| Plane | Host | Role |
|---|---|---|
| Control & Repo | `infra-pi-01` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) all live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS managed by Caddy.

---

## Configuration & Components

### Key Features & API Endpoints

| Feature | Endpoint | Purpose |
|---|---|---|
| Project listing | `GET /api/projects` | Active projects + archives |
| Archive snapshot | `POST /api/project/archive` | Tasks, artifacts, Git → `archive/` |
| Restore | `POST /api/project/restore` | Reverts archive to workspace |
| Delete archive | `POST /api/project/archive/delete` | Permanently removes snapshot |
| Sandbox deploy | `POST /api/project/deploy-sandbox` | Syncs files to `sandbox.home` |

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during the Atomic Dev Decomposition stage without leaving the Kanban board.

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. Artifacts are transferred via SSH using `tar --exclude=.git` to keep the staging copy lean.

### Persistence Strategy

Because `infra-pi-01` boots diskless via Alpine PXE, all mutable state is written to the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`. The OpenRC overlay (`infra-pi-01.apkovl.tar.gz`) is stored on `pihole.home` and fetched at boot, ensuring the `ee-kanban` service definition and its dependencies survive every reboot cycle.

---

## Deployment & Wiring

### Ports & Services

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP/HTTPS |
| Sandbox preview | `8095` | HTTP |
| DNS & TLS ingress | `53`, `443` | UDP/TCP |

### Service Management

The Kanban runner is managed as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Start, stop, and restart follow standard OpenRC conventions:

```bash
rc-service ee-kanban restart
```

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner`, restarting the OpenRC service, and ensuring the persistent data directory at `/mnt/telemetry-data/kanban` remains intact.

### Sandbox Wiring

The sandbox plane on `sandbox.home` listens on port `8095` and serves static or dynamic prototypes from `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. Deployment is triggered from the Kanban UI or API—no manual SSH is required for routine artifact promotion.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility and core functionality. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets all specifications under realistic conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at production scale. |
| **Kanban** | A visual workflow management method using boards and cards to track work items through stages. |
| **LLM** | *Large Language Model* — AI model (e.g., GPT, LLaMA) capable of reasoning, code generation, and text analysis. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. |
| **PXE** | *Preboot Execution Environment* — Network boot protocol allowing machines to load an OS without a local disk. |
| **APKOVl** | *Alpine Package Keeper Overlay* — A tarball preserving Alpine Linux configuration across diskless boots. |
| **DNS** | *Domain Name System* — Translates human-readable hostnames to IP addresses. |
| **TLS** | *Transport Layer Security* — Encrypts network traffic; here managed via Cloudflare DNS-01 wildcard certs. |
| **IaC** | *Infrastructure as Code* — Managing infrastructure through declarative, version-controlled definitions (e.g., Ansible). |
| **SSH** | *Secure Shell* — Encrypted protocol for remote command execution and file transfer. |
| **API** | *Application Programming Interface* — Defined endpoints allowing programs to interact with the Kanban system. |
| **srcdoc** | An HTML `<iframe>` attribute that renders inline HTML content directly, used for live preview. |
| **mSATA** | A compact form factor for SATA SSDs, used here as persistent USB-attached storage. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:53 AM EST.*
