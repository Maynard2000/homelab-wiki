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
| `/home/maynard/lab-runner` | Raphael runner root |
| `/home/maynard/lab-runner/tools` | Tool definitions directory |
| `/home/maynard/.config/systemd/user` | User-level systemd units |

### 3. Python Virtual Environment

A Python venv is created inside the runner directory, and the Raphael application dependencies are installed into it. This isolates the AI agent's Python packages from system Python.

### 4. Raphael Runner Service

The Raphael web runner is deployed as a **user-level systemd service** listening on **port 8090**. It provides the FastAPI-based AI agent interface that powers the homelab's conversational and orchestration capabilities.

---

## How It Is Wired Together

### Deployment Flow

1. **Ansible playbook** (`ai-master.yml`) targets `hosts: ai-master` with `become: true`.
2. Key variables:
   - `ctrl_user`: `maynard`
   - `ctrl_home`: `/home/maynard`
   - `runner_dir`: `/home/maynard/lab-runner`
   - `raphael_port`: `8090`
3. Packages are installed, directories are created, the venv is provisioned, and the service is started.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| Raphael Runner | 8090 | HTTP (FastAPI) |

### Service Management

The Raphael runner runs as a **user-level systemd unit** (not a system-level service), placed in `~/.config/systemd/user/`. This means it starts with the user's session and is managed via `systemctl --user`.

### Recent Feature Work

Based on recent commits, the orchestrator has gained:

- **4-zone KV cache architecture** — a memory management strategy for context windows
- **Thread lifecycle management** — structured conversation threading
- **Context-aware `create_tool` gate** — tools are only created when contextually appropriate
- **Tool parse/lint error cap** — consecutive tool parse or lint errors are capped at 2 retries before escalation

### Role in the Cluster

The AI Master Node does **not** perform GPU inference. Instead, it orchestrates:

- **Ansible runs** against all homelab nodes
- **Raphael AI sessions** that can invoke tools and manage infrastructure
- **Wiki and documentation** generation and maintenance

Inference workloads are delegated to GPU-equipped nodes elsewhere in the cluster. The AI Master is purely the brain — planning, tool execution, and coordination.

---

## Quick Reference

| Item | Value |
|------|-------|
| **Hostname** | `ai-master` |
| **IP** | `192.168.1.102` |
| **User** | `maynard` |
| **Runner Dir** | `/home/maynard/lab-runner` |
| **Port** | `8090` |
| **Playbook** | `homelab-iac/playbooks/ai-master.yml` |
| **Service Type** | User-level systemd |
| **GPU** | None (CPU-only orchestration) |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:29 PM EST.*
