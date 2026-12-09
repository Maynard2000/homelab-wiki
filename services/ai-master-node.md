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

- `/home/maynard/lab-runner` — root of the Raphael runner workspace
- `/home/maynard/lab-runner/tools` — tool definitions and scripts
- `/home/maynard/.config/systemd/user` — user-level systemd unit files

All directories are owned by `maynard:maynard` with mode `0775`.

### 3. Raphael Runner

A Python virtual environment is created inside the runner directory, and the Raphael application is installed into it. The runner exposes a **FastAPI web interface on port 8090** (`raphael_port: 8090`). This is the AI agent interface that orchestrates tool calls, manages conversation context, and coordinates with other homelab services.

### 4. Recent Orchestrator Enhancements

Per recent commits, the orchestrator now includes:

- **4-zone KV cache architecture** — manages context windows across multiple zones for efficient memory use
- **Thread lifecycle management** — handles creation, persistence, and cleanup of conversation threads
- **Context-aware `create_tool` gate** — dynamically decides when to instantiate new tools based on conversation context
- **Tool parse/lint error cap** — consecutive tool parse or lint errors are capped at 2 retries before escalation

---

## How It Is Deployed & Wired Together

### Deployment Flow

1. **Provisioning:** The playbook `ai-master.yml` targets `hosts: ai-master` with `become: true` (root escalation). It installs packages, creates directories, sets up the Python venv, and installs Raphael.
2. **Service Management:** Raphael runs as a **user-level systemd service** under `maynard`, with unit files stored in `~/.config/systemd/user/`. This keeps the service isolated from system-level daemons.
3. **Wiki Guard:** A `_wiki_guard` module enforces path/Markdown linting, mobile table constraints (max 4 columns), and defensive JSON/Markdown parsing with error recovery.

### Key Ports & Endpoints

| Service | Port | Protocol |
|---------|------|----------|
| Raphael Runner | `8090` | HTTP (FastAPI) |

### Data Flow

- **Inbound:** User requests hit the Raphael FastAPI endpoint on port 8090. The orchestrator processes them, manages thread context via the 4-zone KV cache, and dispatches tool calls as needed.
- **Outbound:** Tool calls may reach other homelab nodes (e.g., inference nodes running `llama-server`). Results flow back through the orchestrator to the user.
- **Ansible:** The `ai-master` node itself runs Ansible playbooks to configure other nodes in the cluster, making it the IaC execution host.

### Variables Reference

| Variable | Value |
|----------|-------|
| `ctrl_user` | `maynard` |
| `ctrl_home` | `/home/maynard` |
| `runner_dir` | `/home/maynard/lab-runner` |
| `raphael_port` | `8090` |

---

## Summary

The AI Master Node is a lean, CPU-only orchestration hub. It doesn't run inference itself — instead, it coordinates the cluster: executing Ansible playbooks, serving the Raphael AI agent interface on port 8090, and managing tool lifecycles with recent improvements to caching, thread management, and error handling. Its single-DIMM configuration leaves room for a RAM upgrade, but the lack of a discrete GPU means it will always remain a control-plane node rather than a compute node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:04 AM EST.*
