# AI Master Node — Deep Dive

## Overview

The **AI Master Node** (`ai-master`) is the control plane and Raphael runner host in the homelab cluster. It serves as the orchestration brain — running Ansible, hosting the Raphael web runner (a FastAPI-based AI agent interface), and managing user-level systemd services. It is a compact Lenovo ThinkCentre with an Intel i5-8500T, 16 GB RAM, and integrated UHD Graphics 630 (no discrete GPU), making it a CPU-only orchestration node rather than an inference node.

---

## Hardware Profile

| Component | Detail |
|-----------|--------|
| **Node** | `ai-master` (`192.168.1.102`) |
| **Chassis** | Lenovo ThinkCentre (10T8S2BC00, board 312D) |
| **CPU** | Intel Core i5-8500T @ 2.10 GHz (6c/6t, max 3.5 GHz) |
| **RAM** | 16 GB DDR4-2666 (SK Hynix, single DIMM) |
| **Storage** | 238.5 GB Lenovo NVMe 2280S SSD |
| **GPU** | Intel UHD Graphics 630 (integrated) |
| **Network** | Intel I219-V GbE (`eno1`, 1000 Mb/s) |
| **BIOS** | LENOVO M1UKT28A (2019-02-18) |

> **Note:** The second DIMM slot (ChannelB-DIMM0) is empty, leaving a clear upgrade path to 32 GB. There is no discrete GPU, so all AI inference workloads are routed to other nodes (e.g., `z170n` with a GTX 1080 Ti running `llama-server`).

---

## What Is Installed & Configured

The node is provisioned via the Ansible playbook `homelab-iac/playbooks/ai-master.yml`. Here's what it sets up:

### 1. Control-Plane Packages

Installed via `apt`:

| Package | Purpose |
|---------|---------|
| `ansible` | Infrastructure-as-code orchestration engine |
| `git` | Version control for repo operations |
| `jq` | JSON processing for tool pipelines |
| `python3-venv` | Python virtual environment support |

### 2. Directory Structure

The playbook creates the following directories under user `mayn`:

- `~/homelab-iac/` — the infrastructure-as-code repository
- `~/wiki.home/` — the homelab knowledge base
- `~/services/raphael-web/` — the Raphael web runner application

### 3. Raphael Web Service

The primary service on this node is **`raphael-web.service`**, a user-level systemd unit that runs the Raphael AI agent interface:

- **Port:** `8090`
- **Unit:** `raphael-web.service` (user-level, enabled)
- **State:** Running and active (confirmed in `profile_infra.yaml` with zero drift)

This service exposes the FastAPI-based web interface through which Raphael processes tasks, executes tools, and coordinates across the cluster.

---

## What Each Service Does (Plain English)

### Raphael Web Runner

Raphael is the AI agent that powers this homelab's automation. The `raphael-web` service on port `8090` provides:

- **Task execution:** Accepts and processes operational tasks (service bringup, diagnostics, config changes)
- **Tool pipeline:** Runs mutating and read-only tools with confirmation gates (e.g., `reset_sandbox` requires explicit confirmation before executing an immutable overlayroot reset)
- **Heartbeat monitoring:** A 180-second background hang-watchdog is wired into task heartbeats and the ticket engine, ensuring stalled tasks are detected and escalated
- **Sandbox management:** The `reset_sandbox` tool uses `homelab-iac` inventory to verify boot timestamp changes after an overlayroot reset, providing a verified rollback mechanism

### Ansible Orchestration

This node is the designated Ansible control plane. All infrastructure changes across the cluster flow through playbooks in `~/homelab-iac/playbooks/`. The node's roles are defined as:

- `control-plane` — manages cluster configuration
- `ansible-orchestrator` — executes playbooks against target nodes

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Provisioning:** The playbook `homelab-iac/playbooks/ai-master.yml` targets `hosts: ai-master` and installs packages, creates directories, and configures the Raphael web service.
2. **Service startup:** `raphael-web.service` is a user-level systemd unit, started and enabled automatically after provisioning.
3. **Profile registration:** The node's hardware specs, roles, and services are registered in `homelab-iac/profile_infra.yaml`, which tracks defined vs. detected state and reports drift (currently: **none**).

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| `raphael-web` | `8090` | HTTP (FastAPI) |

The node communicates with other cluster nodes via SSH on standard port 22 for Ansible playbook execution.

### Data Flow

```
User/Trigger → raphael-web (:8090) → Task Engine
                                        ↓
                              Tool Execution (with confirmation gates)
                                        ↓
                              Ansible Playbooks → Target Nodes
                                        ↓
                              Heartbeat Watchdog (180s timeout)
```

### Recent Changes (Git Log)

Recent commits have focused on hardening the tool pipeline:

- **`reset_sandbox`** added to the mutating tools confirmation gate, with inventory-aware boot timestamp verification
- **`create_tool`** hardened with fence/think stripping and syntax retry logic
- **Worker rename:** `pi4-worker-01` renamed to `worker-01` across telemetry, triage, and inventory
- **Hang-watchdog:** 180-second background watchdog wired into task heartbeats and the ticket engine

---

## Key Facts at a Glance

- **No GPU** — all inference is offloaded to other nodes
- **Single DIMM** — upgrade path to 32 GB available
- **Zero drift** — defined profile matches detected state
- **No loaded models** — this node does not run LLM inference locally
- **User-level systemd** — services run under user `mayn`, not root

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:06 PM EST.*
