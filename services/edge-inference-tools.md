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

## 2. What Each Service Does (Plain English)

### Tiered Inference Strategy

The homelab uses a **multi-model routing** approach:

- **Router model** (`qwen2.5-3b-router` on `orin-nano`): A lightweight model that classifies incoming requests and decides which tier should handle them. It runs fast and cheap, acting as a dispatcher.
- **Fast tier** (`qwen2.5-coder-14b` on `z170n`): Handles everyday queries, code completion, and tool-loop interactions. The GTX 1080 Ti's 11 GB VRAM is sufficient for 14B-class models at good token rates.
- **Heavy tier** (`agx-orin`): Reserved for complex reasoning, multi-file code surgery, and vision-language tasks that need 32B-class parameters or multimodal input.

### Vision Analysis Tool

The `vision_analyze.py` tool (registered in the lab-runner tool registry on `ai-master`) sends images to the AGX Orin's Qwen2.5-VL-7B endpoint. It can interpret:

- Screenshots and terminal captures
- Diagrams and architecture sketches
- Photographs and scanned documents

### Tool Registry & Agent Framework

The LLM agent (Raphael) operates through a **harness** that manages tool invocations. Recent commits have hardened this system:

- **4-zone KV cache architecture** (commit `350d283`): The orchestrator now manages four distinct KV cache zones, enabling thread lifecycle management and context-aware tool gating via `create_tool`.
- **Tool error capping** (commit `44e802c`): Consecutive tool parse/lint errors are capped at 2 retries, preventing runaway loops.
- **Defensive parsing** (commit `e81bcd5`): Tool JSON and Markdown parsing now includes error recovery to handle malformed responses gracefully.

### Supporting Tools

The tool registry includes several other plugins:

- **`read_inventory`**: Lists all known cluster machines, their IPs, OS, hardware, RAM, and GPUs from `inventory.json`.
- **`fetch_url`**: Fetches and extracts readable plain text from HTTP/HTTPS URLs.
- **`git_sync`**: Stages, commits, and pushes changes in allowed local repos (`raphael` or `homelab-iac`).
- **`remember_fact`**: Appends bullet points to `MEMORY.md` for persistent knowledge.
- **`save_skill`**: Appends validated multi-step runbooks to `SKILLS.md` for future reuse.
- **`stage_netboot`**: Stages hands-free netboot profiles on the PXE server.
- **`web_search`**: Searches the public web for documentation, releases, and troubleshooting info.
- **`wiki_read` / `wiki_search`**: Read-only access to all Markdown pages on `wiki.home`.

---

## 3. How It's Deployed & Wired Together

### z170n — GPU Inference Compute Node

The `z170n` node is configured via the Ansible playbook `homelab-iac/playbooks/z170n.yml`, which sets up:

- **llama.cpp** server on port **8080**
- **GTX 1080 Ti** GPU acceleration
- GGUF model loading (currently `Qwen4-35B-A3B-UD-IQ4_XS`)

The playbook targets `hosts: z170n` and handles GPU driver setup, model file placement, and service configuration.

### agx-orin — Edge AI Node

The AGX Orin runs heavier models and vision workloads. Based on hardware inventory data:

- **CPU**: NVIDIA Xavier
- **GPU**: NVIDIA Orin with Tensor Processing Unit (TPU) for AI inference
- **Memory**: 12 GB DDR4
- **Storage**: 128 GB eMMC
- **Connectivity**: Ethernet, USB, HDMI, Camera Interfaces
- **Power**: 12V input, 5V output
- **Form Factor**: Compact, suitable for edge computing

The node hosts both the Qwen2.5-VL-7B vision model and the 32B-class reasoning model.

### orin-nano — Router Node

The `orin-nano` runs the lightweight `qwen2.5-3b-router` model that classifies and dispatches incoming requests to the appropriate inference tier.

### Data Flow

1. **User request** arrives at the harness on `ai-master`.
2. **Router model** on `orin-nano` classifies the request (simple vs. complex vs. vision).
3. **Simple queries** → routed to `z170n` (port 8080, GTX 1080 Ti).
4. **Complex reasoning** → routed to `agx-orin` (32B model).
5. **Vision tasks** → `vision_analyze.py` tool invoked, sends image to `agx-orin` (Qwen2.5-VL-7B).
6. **Tool calls** → managed by the orchestrator with 4-zone KV cache and 2-retry error cap.

### Recent Infrastructure Changes

- **Wiki guard hardening** (commits `c1c32d0`, `5c1e1ca`, `e81bcd5`): Centralized path/Markdown linting, max 4-column mobile table enforcement, and defensive error recovery in the wiki pipeline.
- **Inventory updates** (commit `258626f`): Discovered node inventory state refreshed.

---

> **Status**: Exact IP addresses for `agx-orin`, `z170n`, `orin-nano`, and `ai-master` are not present in the current Canonical Git Files. Run `read_inventory` to retrieve the authoritative

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:45 AM EST.*
