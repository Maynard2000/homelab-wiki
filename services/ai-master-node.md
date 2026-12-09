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

| Path | Purpose |
|------|---------|
| `/home/maynard/lab-runner` | Raphael runner root directory |
| `/home/maynard/lab-runner/tools` | Tool definitions for the AI agent |
| `/home/maynard/.config/systemd/user` | User-level systemd unit files |

### 3. Python Virtual Environment

A Python venv is created inside the runner directory, and the Raphael application dependencies are installed into it. This isolates the AI agent's Python packages from the system Python.

---

## What Each Service Does (Plain English)

### Raphael Runner

The **Raphael Runner** is a FastAPI web application that serves as the AI agent interface. It listens on **port 8090** and provides:

- **Conversational AI interface** — accepts user prompts and orchestrates tool calls
- **Tool execution pipeline** — the `tools/` directory contains JSON/YAML tool definitions that the agent can invoke (e.g., querying homelab state, running diagnostics)
- **4-zone KV cache architecture** — manages conversation context across four cache zones with thread lifecycle management and context-aware tool gating
- **Error recovery** — caps consecutive tool parse/lint errors at 2 retries to prevent runaway loops

### Ansible Control Plane

The node runs Ansible locally to orchestrate the rest of the homelab. Playbooks in `homelab-iac/playbooks/` are executed from this node to configure other hosts (e.g., `orin`, `appliance`, `pi4-worker-01`).

### User-Level Systemd Services

Raphael runs as a **user-level systemd service** (units stored in `~/.config/systemd/user/`). This means it starts on login/boot without root privileges, keeping the attack surface minimal.

---

## How It's Wired Together

### Deployment Flow

1. **Provisioning:** `ansible-playbook homelab-iac/playbooks/ai-master.yml` targets `hosts: ai-master` with `become: true`
2. **Packages:** `apt` installs control-plane tools with a 1-hour cache TTL
3. **Directories:** Ansible creates `lab-runner/`, `tools/`, and the systemd user config dir with mode `0775`
4. **Venv + App:** Python venv is created; Raphael dependencies installed
5. **Service:** User-level systemd unit starts the FastAPI app on port **8090**

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| Raphael Runner | 8090 | HTTP (FastAPI) |

### Data Flow

```
User → :8090 (Raphael FastAPI)
         → Tool parse/lint (max 2 retries)
         → 4-zone KV cache (context management)
         → Tool execution (homelab queries, diagnostics)
         → Response to user
```

### Key Variables (from playbook)

- `ctrl_user`: `maynard`
- `ctrl_home`: `/home/maynard`
- `runner_dir`: `/home/maynard/lab-runner`
- `raphael_port`: `8090`

---

## Recent Changes

Recent commits show active development on the orchestrator:

- **4-zone KV cache** with thread lifecycle and context-aware `create_tool` gate
- **Tool error cap** — consecutive parse/lint errors limited to 2 retries
- **Wiki guard** — mobile table linter (max 4 columns), centralized path/markdown linting, defensive JSON/Markdown parsing with error recovery

---

## Service Bring-Up SOP

Per the homelab runbook, bringing up or restarting Raphael follows this sequence:

1. Select the target node (`ai-master`)
2. Ensure `/home/maynard/lab-runner` exists
3. Deploy via `homelab-iac/playbooks/ai-master.yml`
4. Start/enable the user-level systemd unit
5. Verify: health check on `:8090`, review logs, rollback if needed
6. Commit changes to `homelab-iac` and update wiki

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:17 AM EST.*
