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

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home` with a `302` redirect to `https://maynard-homelab.dev`, using Cloudflare DNS-01 wildcard TLS via Caddy.

---

## Configuration & Components

### Key Features & API Endpoints

The runner exposes a [REST API](/glossary#rest-api) for project lifecycle management:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | List active projects & archives |
| `/api/project/archive` | `POST` | Snapshot tasks, artifacts, Git repo |
| `/api/project/restore` | `POST` | Restore from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently remove archive |
| `/api/project/deploy-sandbox` | `POST` | Sync files to `sandbox.home` |

### Multi-Project & Archive Manager

The **📁 Projects & Archives** panel provides timestamped archive snapshots into `archive/<ID>_<TS>/`. Restoring an archive rehydrates tasks, artifacts, and the Git repo back into the active workspace. Deletion is permanent—no soft-delete or trash layer.

### Real-Time Live Preview

The **🖥️ Live Preview** panel is a docked split-pane drawer with:

- Live local browser `srcdoc` rendering
- `</> Code` toggle for source inspection
- Auto-refresh triggered on `AI-Dev` file writes and patches

### Sandbox Deployment

The **🚀 Sandbox** button triggers `POST /api/project/deploy-sandbox`, which syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This gives instant remote access to prototypes without manual SSH.

### Hardware Metrics Collection

The `lab-runner/metrics_ring.py` script collects GPU utilization, power draw (via INA3221 I²C sensors), and thermal zone temperatures from Linux sysfs paths (`/sys/class/thermal/`, `/sys/class/drm/`). This feeds real-time hardware telemetry into the runner's monitoring loop.

---

## Deployment & Wiring

### Service Management

The `ee-kanban` service runs under **OpenRC** on Alpine Linux. Because `infra-pi-01` boots diskless via PXE, all persistent state is captured in `infra-pi-01.apkovl.tar.gz` (hosted on `pihole.home`) and restored at boot. The service binary and project data reside on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`.

### Ports & Network

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| DNS/TLS ingress | `443` | HTTPS (Caddy) |

### Deploying Updates

Updates are pushed via [Ansible](/glossary#ansible) from the homelab [IaC](/glossary#iac) repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles file sync, service restart, and any configuration changes needed to bring the runner up to date.

### Sandbox SSH Sync

Artifact deployment to `sandbox.home` uses SSH with `tar --exclude=.git` to transfer project files into `/mnt/ssd/ee-sandbox/<PROJECT_ID>`. The detached HTTP server on `:8095` is restarted automatically after sync, making prototypes available at `sandbox.home:8095/<PROJECT_ID>/`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **EVT** | Engineering Validation Test — first physical prototype build to verify design feasibility |
| **DVT** | Design Validation Test — refined build confirming the design meets spec |
| **PVT** | Production Validation Test — final build validating manufacturing readiness |
| **Kanban** | Visual workflow board with columns representing task states (e.g., To Do, In Progress, Done) |
| **LLM** | Large Language Model — AI model (e.g., GPT, Llama) used for reasoning and code generation |
| **OpenRC** | Init system used by Alpine Linux for managing services at boot |
| **PXE** | Preboot Execution Environment — network boot protocol for diskless machines |
| **apkovl** | Alpine Linux overlay archive — captures persistent state for diskless boot restoration |
| **mSATA** | Mini-SATA SSD form factor — compact solid-state storage used here for persistence |
| **IaC** | Infrastructure as Code — managing servers via declarative configs (Ansible playbooks) |
| **DNS** | Domain Name System — translates hostnames to IP addresses |
| **TLS** | Transport Layer Security — encrypts HTTP traffic (HTTPS) |
| **Caddy** | Web server supporting automatic HTTPS with Cloudflare DNS-01 challenges |
| **sysfs** | Linux virtual filesystem exposing kernel and hardware info at `/sys/` |
| **INA3221** | I²C power monitor chip used to measure voltage and current draw |
| **srcdoc** | HTML attribute allowing inline iframe content without a separate URL |
| **REST API** | Architectural style using HTTP methods (GET, POST) for stateless operations |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:38 AM EST.*
