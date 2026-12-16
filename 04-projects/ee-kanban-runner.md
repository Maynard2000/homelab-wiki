# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform for hardware development cycles spanning **EVT**, **DVT**, and **PVT** phases. It pairs a visual Kanban board with an autonomous AI task runner enforcing a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase where the LLM reasons about system structure.
2. **Gate** — A validation checkpoint that must pass before implementation begins.
3. **Atomic Dev Decomposition** — Breaks approved work into isolated, individually testable units.

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint for portability across cloud and local inference backends.

### Homelab Architecture (Split Control vs. Execution)

The platform separates responsibilities across two planes with DNS-level ingress:

| Plane | Host | Role |
|---|---|---|
| Control & Repo | `infra-pi-01.home` (`:8088`) | Kanban board, API, Git repos |
| Staging & Runtime | `sandbox.home` (`:8095`) | Live prototype serving |
| Ingress & DNS | `pihole.home` | Split-DNS redirect, TLS |

**Control Plane & Repo Host** (`infra-pi-01.home:8088`) runs as an OpenRC service (`ee-kanban`) from `/opt/ee-kanban-runner`. It persists across diskless Alpine PXE boots via `infra-pi-01.apkovl.tar.gz` stored on `pihole.home`. Board state (`.board_state.json`), config (`config.json`), archives (`archive/`), and per-project Git repos (`projects/<PROJECT_ID>`) all live on the persistent USB mSATA SSD at `/mnt/telemetry-data/kanban`.

**Staging & Runtime Plane** (`sandbox.home:8095`) receives project artifacts over SSH (`tar --exclude=.git`) into `/mnt/ssd/ee-sandbox/<PROJECT_ID>` and serves live prototypes on port `8095`.

**Ingress & Split-DNS** (`pihole.home`) handles `http://kanban.home`, issuing a `302` redirect to `https://maynard-homelab.dev` using Cloudflare DNS-01 wildcard TLS managed by Caddy.

---

## Configuration & Components

### Key Features & API Endpoints

**Multi-Project & Archive Manager** (`📁 Projects & Archives`):

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/projects` | `GET` | Lists active projects & archives |
| `/api/project/archive` | `POST` | Snapshots tasks, artifacts, Git |
| `/api/project/restore` | `POST` | Restores from archive snapshot |
| `/api/project/archive/delete` | `POST` | Permanently removes archive |

**Real-Time Live Preview** (`🖥️ Live Preview`):
A docked split-pane drawer with live local browser `srcdoc` rendering, a `</> Code` toggle, and auto-refresh triggered on `AI-Dev` file writes or patches. This gives immediate visual feedback during atomic dev decomposition without leaving the Kanban board.

**Sandbox Deployment** (`🚀 Sandbox`):
`POST /api/project/deploy-sandbox` syncs project files to `sandbox.home` and restarts the detached preview HTTP server on `:8095`. This closes the loop: design on the control plane, validate on the staging plane.

### Persistent Storage Layout

All stateful data resides on the USB mSATA SSD mounted at `/mnt/telemetry-data/kanban`:

| Path | Contents |
|---|---|
| `.board_state.json` | Kanban board state |
| `config.json` | Runner & LLM config |
| `archive/` | Timestamped project snapshots |
| `projects/<PROJECT_ID>` | Per-project Git repos |

On the sandbox plane, artifacts land at `/mnt/ssd/ee-sandbox/<PROJECT_ID>`.

---

## Deployment & Wiring

### Service Management

The Kanban runner runs as an **OpenRC** service named `ee-kanban` on `infra-pi-01`. Because the host boots diskless via Alpine PXE, the service definition and all runtime dependencies are baked into the overlay archive `infra-pi-01.apkovl.tar.gz`, which is served by `pihole.home` at boot time. This means the service survives reboots without any local disk persistence beyond the USB mSATA SSD.

### Deploying Updates

Updates are pushed via Ansible from the homelab IaC repository:

```bash
cd ~/homelab-iac && ansible-playbook -i inventory.ini deploy-ee-kanban.yml
```

This playbook handles syncing the latest runner code to `/opt/ee-kanban-runner` and restarting the OpenRC service.

### Ports & Network Summary

| Service | Port | Protocol |
|---|---|---|
| Kanban board & API | `8088` | HTTP |
| Sandbox preview | `8095` | HTTP |
| DNS / TLS ingress | `53`, `443` | DNS, HTTPS |

External access flows through `pihole.home` → Caddy (Cloudflare DNS-01 wildcard TLS) → `https://maynard-homelab.dev`. Internal SSH transfers between control and staging planes use `tar` over SSH with `.git` directories excluded to keep sandbox payloads lean.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Acronym / Term | Plain-English Definition |
|---|---|
| **EVT** | *Engineering Validation Test* — First hardware build phase to verify design feasibility. |
| **DVT** | *Design Validation Test* — Second phase confirming the design meets specs in realistic conditions. |
| **PVT** | *Production Validation Test* — Final phase validating the manufacturing process at scale. |
| **Kanban** | A visual task-management board (columns like "To Do," "In Progress," "Done") used to track workflow items. |
| **TDD** | *Test-Driven Development* — Writing unit tests before (or alongside) code to enforce correctness. |
| **LLM** | *Large Language Model* — An AI model (e.g., GPT, Llama) capable of reasoning and generating code. |
| **OpenRC** | A lightweight init/system service manager used by Alpine Linux and other minimal distros. |
| **PXE** | *Preboot Execution Environment* — Booting a machine over the network instead of a local disk. |
| **APKOVl** | *Alpine Package Keeper Overlay* — A tarball that Alpine Linux loads at boot to persist packages and config on diskless systems. |
| **mSATA SSD** | A small-form-factor SATA solid-state drive, often used as compact persistent storage. |
| **DNS** | *Domain Name System* — The internet's phonebook, translating hostnames to IP addresses. |
| **Split-DNS** | A DNS setup where internal clients resolve hostnames differently than external ones. |
| **TLS** | *Transport Layer Security* — Encryption protocol that secures HTTP traffic (the successor to SSL). |
| **Caddy** | A web server known for automatic HTTPS certificate management. |
| **DNS-01** | A certificate validation method proving domain ownership via a DNS TXT record (used for wildcard certs). |
| **IaC** | *Infrastructure as Code* — Managing servers and services through declarative config files (e.g., Ansible). |
| **Ansible** | An automation tool that provisions and configures machines using YAML playbooks. |
| **API** | *Application Programming Interface* — A set of HTTP endpoints that programs use to interact with a service. |
| **Git** | A version-control system for tracking changes to code and files over time. |
| **SSH** | *Secure Shell* — An encrypted protocol

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:45 PM EST.*
