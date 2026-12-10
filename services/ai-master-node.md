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

- **`/home/maynard/lab-runner/`** — root of the Raphael runner application
- **`/home/maynard/lab-runner/tools/`** — tool definitions and scripts the AI agent can invoke
- **`/home/maynard/.config/systemd/user/`** — user-level systemd unit files for the Raphael service

### 3. Python Virtual Environment

A dedicated Python venv is created inside the runner directory, and Raphael's dependencies are installed into it. This isolates the AI agent's Python stack from system packages.

### 4. Raphael Runner Service

The Raphael web runner listens on **port 8090** (defined as `raphael_port` in the playbook vars). It is managed as a **user-level systemd service** (unit files placed in `~/.config/systemd/user/`), started and enabled via the standard service bring-up SOP: deploy via Ansible → start with systemd → verify health and logs.

---

## How It Is Wired Together

### Deployment Flow

1. **Ansible playbook** (`ai-master.yml`) targets `hosts: ai-master` with `become: true`.
2. Key variables:
   - `ctrl_user: maynard`
   - `ctrl_home: /home/maynard`
   - `runner_dir: /home/maynard/lab-runner`
   - `raphael_port: 8090`
3. Tasks run in order: install packages → create directories → set up venv → install Raphael → configure systemd user unit → start and enable.

### Service Architecture

The AI Master Node runs the **Raphael orchestrator**, which has evolved through recent commits to include:

- **4-zone KV cache architecture** — manages conversation context across multiple memory zones for efficient LLM interaction.
- **Thread lifecycle management** — handles creation, routing, and teardown of agent threads.
- **Context-aware `create_tool` gate** — dynamically decides when to instantiate new tools based on conversation context.
- **Tool parse/lint error cap** — consecutive tool parse or lint errors are capped at 2 retries before escalation, preventing runaway loops.
- **Dynamic LLM node routing** — the orchestrator routes inference requests to available GPU nodes (like `z170n`) based on mode and availability.
- **Mode-aware Auto routing** — supports Agent, Brainstorm, and Raw themes with dedicated routing logic.

### Data Flow

```
User → Raphael Web UI (:8090)
         ↓
   Orchestrator (KV cache, thread mgmt)
         ↓
   Tool execution (local, in /lab-runner/tools/)
         ↓
   LLM inference → routed to GPU nodes (e.g., z170n)
```

The node itself does **not** run inference — it orchestrates. All heavy LLM compute is delegated to GPU-equipped nodes in the cluster. The `ai-master` focuses on:

- Serving the web interface
- Managing tool execution pipelines
- Maintaining conversation state via the KV cache
- Routing requests to appropriate inference backends

### Post-Deployment Hygiene

Per the service bring-up SOP:
- Health checks verify the service is responding on port 8090.
- Logs are reviewed for errors or warnings.
- Changes are committed to the `homelab-iac` repository.
- The wiki is updated to reflect any new services or configuration changes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:23 PM EST.*
