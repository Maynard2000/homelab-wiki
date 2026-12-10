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

- `~/homelab-iac/` — cloned infrastructure repo
- `~/ Raphael/` — Raphael runner application root
- `~/ Raphael/venv/` — Python virtualenv for Raphael dependencies

### 3. Raphael Web Service

The primary service on this node is **`raphael-web.service`**, a user-level systemd unit:

- **Port:** `8090`
- **State:** enabled and running
- **Role:** Serves the Raphael AI agent web interface (FastAPI-based)

This is the sole defined service in the node's profile (`profile_infra.yaml`) and is confirmed as actively running with no drift.

---

## What Each Service Does (Plain English)

### Raphael Web Runner (`raphael-web.service`)

Raphael is the homelab's AI agent interface. It provides:

- **Web UI** on port `8090` — a browser-accessible chat/tool interface for interacting with the AI agent
- **Tool execution** — the agent can invoke homelab tools (e.g., `reset_sandbox`, mutating tools behind confirmation gates)
- **Task heartbeats & hang-watchdog** — a 180-second background watchdog monitors task liveness and feeds into the ticket engine
- **Sandbox management** — the `reset_sandbox` tool performs immutable overlayroot resets, verified against boot timestamp changes and wired through `homelab-iac` inventory

### Ansible Orchestration

The node acts as the **ansible-orchestrator** role — it is the node from which infrastructure playbooks are run against the rest of the cluster. The `homelab-iac` repo and its `inventory.ini` live here, making `ai-master` the single source of truth for cluster-wide configuration management.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Provisioning:** The playbook `homelab-iac/playbooks/ai-master.yml` targets `hosts: ai-master` and installs packages, creates directories, and configures the Raphael venv.
2. **Service Registration:** `raphael-web.service` is registered in `profile_infra.yaml` with port `8090`, unit name `raphael-web.service`, and state `enabled`.
3. **Profile Validation:** The profile system tracks defined vs. detected state. Currently: **drift = none**, status = **active**.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| `raphael-web` | `8090` | HTTP |

The node communicates over `eno1` at 1000 Mb/s (Intel I219-V). No Docker is configured (`docker: none` per profile), and no models are loaded locally (`loaded_models: []`).

### Data Flow

```
User Browser → :8090 → raphael-web (FastAPI)
                           ↓
                    Tool Engine (sandbox reset, mutating tools)
                           ↓
                    homelab-iac inventory.ini → remote nodes
                           ↓
                    Ansible playbooks → cluster-wide changes
```

### Recent Changes (Git Log Highlights)

- **`reset_sandbox` tool** added with immutable overlayroot reset, confirmation gate, and boot-timestamp verification against `homelab-iac` inventory
- **Hang-watchdog** (180s) wired into task heartbeats and ticket engine
- **Worker rename:** `pi4-worker-01` → `worker-01` in telemetry, triage, and inventory
- **Tool hardening:** `create_tool` fence/think stripping and syntax retry logic improved

---

## Role Summary

| Role Type | Value |
|-----------|-------|
| **Defined** | control-plane, ansible-orchestrator |
| **Detected** | control-plane, ansible-orchestrator |
| **Future** | *(none planned)* |
| **Drift** | none |

The AI Master Node is fully aligned between declared intent and detected reality — a clean, stable control plane with no configuration drift.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:53 PM EST.*
