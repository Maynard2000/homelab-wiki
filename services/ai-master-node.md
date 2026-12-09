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

- **`/home/maynard/lab-runner/`** — root of the Raphael runner workspace
- **`/home/maynard/lab-runner/tools/`** — tool definitions and scripts the AI agent can invoke
- **`/home/maynard/.config/systemd/user/`** — user-level systemd unit files for the Raphael service

### 3. Python Virtual Environment

A Python venv is created inside the runner directory, and Raphael's dependencies are installed into it. This isolates the AI agent's Python packages from the system Python.

### 4. Raphael Runner Service

The Raphael runner is a **FastAPI application** that exposes an AI agent interface on **port 8090**. It is managed as a **user-level systemd service** (unit files live in `~/.config/systemd/user/`). The service is started and enabled via systemd's user session.

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** `ai-master.yml` targets `hosts: ai-master` with `become: true`.
2. Key variables:
   - `ctrl_user`: `maynard`
   - `ctrl_home`: `/home/maynard`
   - `runner_dir`: `/home/maynard/lab-runner`
   - `raphael_port`: `8090`
3. Tasks run in order: install packages → create directories → set up venv → install Raphael → configure systemd unit → start and enable the service.

### Network & Ports

| Service | Port | Protocol |
|---------|------|----------|
| Raphael Runner | 8090 | HTTP (FastAPI) |

The Raphael runner listens on `192.168.1.102:8090` and is accessible from other nodes on the LAN. It acts as the entry point for AI agent interactions — receiving prompts, orchestrating tool calls, and returning results.

### Recent Architecture Changes

Per recent commits, the orchestrator now features:

- **4-zone KV cache architecture** — manages context windows across four memory zones for more efficient long-conversation handling
- **Thread lifecycle management** — tracks and manages conversation threads
- **Context-aware `create_tool` gate** — dynamically decides when to create new tools based on conversation context
- **Tool parse/lint error cap** — consecutive tool parse or lint errors are capped at 2 retries before the harness gives up, preventing runaway error loops

### Role in the Cluster

The AI Master Node does **not** run inference locally. Instead, it:

- Orchestrates infrastructure via Ansible playbooks across all homelab nodes
- Hosts the Raphael AI agent interface that can invoke tools and coordinate tasks
- Routes inference requests to GPU-equipped nodes (e.g., `z170n` with GTX 1080 Ti running `llama-server`)
- Manages wiki content and service documentation through the `_wiki_guard` linting pipeline

### Service Bring-Up SOP

Following the standard runbook, bringing up or updating a service on this node involves:

1. Selecting the target node (`ai-master`)
2. Preparing the service directory (e.g., `/opt/<service>`)
3. Deploying via Ansible playbook
4. Starting and enabling the service via systemd
5. Verifying health checks and reviewing logs
6. Committing changes to `homelab-iac` and updating the wiki

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:10 AM EST.*
