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

The playbook creates the following directories under user `maynard`:

- **`/home/maynard/lab-runner`** — root of the Raphael runner workspace
- **`/home/maynard/lab-runner/tools`** — tool definitions and scripts available to the AI agent
- **`/home/maynard/.config/systemd/user`** — user-level systemd unit files for the Raphael service

### 3. Python Virtual Environment

A dedicated Python venv is created inside the runner directory, and Raphael's dependencies are installed into it. This isolates the AI agent's Python stack from the system Python.

### 4. Raphael Runner Service

The Raphael runner is a **FastAPI application** that listens on **port 8090**. It is managed as a **user-level systemd service** (not a system-level unit), which means it runs under `maynard`'s session and can be controlled with `systemctl --user`.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`ai-master.yml`) targets `hosts: ai-master` with `become: true`.
2. Key variables:
   - `ctrl_user: maynard`
   - `ctrl_home: /home/maynard`
   - `runner_dir: /home/maynard/lab-runner`
   - `raphael_port: 8090`
3. The playbook installs packages, creates directories, sets up the venv, and configures the systemd user unit.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| Raphael Runner | 8090 | HTTP (FastAPI) |

The Raphael runner is accessible at `http://192.168.1.102:8090` from the LAN.

### Recent Orchestrator Architecture (from Git)

Recent commits reveal significant evolution of the Raphael orchestrator:

- **4-Zone KV Cache Architecture** — The AI agent now uses a four-zone key-value cache for context management, improving memory efficiency during multi-turn conversations.
- **Thread Lifecycle Management** — Conversation threads have defined lifecycle states, allowing the orchestrator to track and manage active sessions.
- **Context-Aware `create_tool` Gate** — Tool creation is now gated by context checks, preventing redundant or conflicting tool registrations.
- **Tool Parse/Lint Error Cap** — The harness caps consecutive tool parse or lint errors at **2 retries** before giving up, preventing runaway error loops.

### Service Bringup SOP

Per the homelab runbook, deploying or restarting services on this node follows a standard procedure:

1. Select the target node (`ai-master`)
2. Prepare the service directory (`/opt/<service>` or user-space equivalent)
3. Deploy via Ansible playbook (`~/homelab-iac/playbooks/ai-master.yml`)
4. Start and enable the service via systemd
5. Verify with health checks and log review
6. Commit changes to `homelab-iac` and update the wiki

### Data Flow Summary

```
User/LAN Request
  → eno1 (192.168.1.102:8090)
    → FastAPI Raphael Runner (user systemd)
      → Python venv (/home/maynard/lab-runner)
        → Tool execution (/home/maynard/lab-runner/tools)
        → KV Cache (4-zone, in-process)
        → Inference routed to GPU nodes (e.g., z170n)
```

---

## Key Takeaways

- **Role:** Orchestration and AI agent hosting — not inference.
- **User:** All services run under `maynard`, not root.
- **Upgrade path:** Empty DIMM slot allows 32 GB total RAM.
- **Recent focus:** Orchestrator intelligence (cache zones, thread lifecycle, tool gating) rather than hardware expansion.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:23 PM EST.*
