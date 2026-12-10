# Edge Inference & Vision Tools

## Overview

The homelab's edge inference and vision capabilities are distributed across multiple nodes, with specialized hardware handling different tiers of workloads. The system follows a **local-first privacy** philosophy—all inference, vision analysis, and related services run 100% on the LAN and over Tailscale HTTPS, never touching external APIs. Two key components stand out: a **vision analysis tool** powered by Qwen2.5-VL-7B on the Jetson AGX Orin, and a **tiered inference strategy** that routes everyday queries to discrete-VRAM nodes while escalating complex reasoning to the AGX Orin's 32B-class model.

---

## 1. What Is Installed & Configured

| Component | Host (`IP`) | Model / Tool | Purpose |
|:---|:---|:---|:---|
| **Vision Analysis** | `agx-orin` (IP TBD) | Qwen2.5-VL-7B | Image understanding—screenshots, diagrams, terminal captures |
| **Heavy Reasoning** | `agx-orin` (IP TBD) | 32B reasoning model (e.g., Qwen4-35B-A3B-UD-IQ4_XS) | Complex planning, multi-file code surgery |
| **Fast Inference** | `z170n` (IP TBD) | Qwen GGUF models on port 8080 | Everyday queries, tool loops at high token rates |
| **Lab-Runner Tool Registry** | `ai-master` (IP TBD) | `vision_analyze.py`, `stage_netboot.py`, etc. | Python-based tool plugins invoked by the LLM agent |

> **Note:** Exact IPv4 addresses for each node are not present in the current Canonical Git Files. Refer to `inventory.json` (accessible via the `read_inventory` tool) for the authoritative node-to-IP mapping.

The `z170n` node (Intel i7-6700K, NVIDIA GTX 1080 Ti) runs llama.cpp-style inference on port **8080**, currently loaded with `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. The AGX Orin handles the heavier vision-language and reasoning workloads.

---

## 2. What Each Service Does

### Vision Analysis (`vision_analyze.py`)

A Python tool plugin registered in the lab-runner tool registry. When the LLM agent needs to interpret an image—whether a screenshot, a network diagram, or a terminal capture—it invokes `vision_analyze.py`, which sends the image to the Qwen2.5-VL-7B model running on the AGX Orin. The model returns structured text describing the image contents, which the agent then uses to reason about the task at hand.

### Tiered Inference Routing

The orchestrator implements a **mode-aware Auto routing** system (added in commit `1a069cb`) that selects the appropriate inference node based on query complexity:

- **Simple queries** → routed to `z170n` (GTX 1080 Ti, high token throughput, low latency)
- **Complex reasoning** → escalated to `agx-orin` (32B-class model, deeper context understanding)
- **Routing decisions** → handled by `qwen2.5-3b-router` on `orin-nano`, a lightweight model dedicated solely to classification

The orchestrator also features a **4-zone KV cache architecture** (commit `350d283`) with thread lifecycle management and a context-aware `create_tool` gate, ensuring that tool invocations are only created when the conversation context genuinely requires them.

### Tool Execution Harness

The harness (commit `44e802c`) caps consecutive tool parse/lint errors at **2 retries** before aborting, preventing runaway loops when the model generates malformed tool calls. This is a critical safety mechanism for the multi-pass reasoning pipeline.

### Lab-Runner Tool Registry

Hosted on `ai-master`, this registry contains Python-based tool plugins that the LLM agent can invoke during reasoning passes. Key tools include:

- `vision_analyze.py` — image understanding via AGX Orin
- `stage_netboot.py` — PXE netboot profile staging
- `read_inventory` — cluster machine listing with IPs, hardware, and GPU details
- `git_sync` — stage, commit, and push changes in the `raphael` or `homelab-iac` repos
- `wiki_read` / `wiki_search` — access to the homelab wiki at `http://wiki.home`
- `remember_fact` / `save_skill` — persistent memory and runbook storage

---

## 3. How It's Deployed & Wired Together

### Node Configuration

The `z170n` node is provisioned via the Ansible playbook `homelab-iac/playbooks/z170n.yml`, which configures it as a **GPU Inference Compute Node** running llama.cpp with the GTX 1080 Ti. The playbook handles driver installation, model deployment, and service configuration.

### Inference Flow

1. **User query** arrives at the orchestrator
2. **Router model** (`qwen2.5-3b-router` on `orin-nano`) classifies complexity
3. **Auto-routing** selects the target node (`z170n` for fast, `agx-orin` for heavy)
4. **Reasoning pass** executes on the selected node (e.g., `qwen2.5-coder-14b` on `z170n`)
5. **Tool calls** are gated by the context-aware `create_tool` mechanism
6. **Vision requests** are dispatched to `vision_analyze.py` → AGX Orin
7. **Results** are returned through the harness with error-capped retry logic

### Data Flow Summary

- **Inference traffic** stays entirely on the LAN/Tailscale—no external API calls
- **Tool invocations** flow through the lab-runner registry on `ai-master`
- **Inventory and memory** persist in `inventory.json` and `MEMORY.md` respectively
- **Wiki content** is served from `http://wiki.home` with mobile-friendly linting enforced by `_wiki_guard` (commit `c1c32d0`)

### Recent Architecture Changes

The latest commits have added **dynamic LLM nodes**, **dedicated Profile/Machines tabs**, and **Agent/Brainstorm/Raw themes** to the orchestrator UI, giving operators finer control over which models handle which workloads and how conversations are themed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:17 PM EST.*
