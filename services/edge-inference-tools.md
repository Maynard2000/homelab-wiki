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

### `z170n` — GPU Inference Compute Node

- **Hardware:** Intel i7-6700K CPU, NVIDIA GTX 1080 Ti (11 GB VRAM)
- **Role:** Serves as the **fast-path inference engine**. Everyday chat queries, tool-call loops, and lightweight reasoning tasks are routed here.
- **Software:** llama.cpp (or compatible GGUF runtime) exposed on **port 8080**.
- **Model:** Currently loaded with `Qwen4-35B-A3B-UD-IQ4_XS` (a Mixture-of-Experts model quantized to IQ4_XS, split across 2 GGUF shards).
- **Playbook:** Configured via `homelab-iac/playbooks/z170n.yml`, which sets up the GPU inference stack as an Ansible-managed compute node.

### `agx-orin` — Edge AI Node

- **Hardware:** NVIDIA Xavier CPU, NVIDIA Orin GPU, 12 GB DDR4, 128 GB eMMC, with a dedicated Tensor Processing Unit (TPU) for AI acceleration.
- **Role:** Handles **heavy reasoning** (32B-class models) and **vision-language tasks** that require multimodal understanding.
- **Vision Tool:** Runs Qwen2.5-VL-7B for image understanding—screenshots, diagrams, terminal captures, and other visual inputs.
- **Connectivity:** Ethernet, USB, HDMI, camera interfaces; 12V power input.

### Tool Registry (`ai-master`)

The lab-runner tool registry on `ai-master` provides Python-based tool plugins that the LLM agent can invoke during conversations:

- **`vision_analyze.py`** — Sends images to the AGX Orin's vision model for analysis.
- **`stage_netboot.py`** — Stages hands-free netboot profiles on the PXE server.
- **`read_inventory`** — Lists all known cluster machines, IPs, OS, hardware, RAM, and GPUs from `inventory.json`.
- **`fetch_url`** — Fetches and extracts readable plain text from HTTP/HTTPS URLs.
- **`git_sync`** — Stages, commits, and pushes changes in allowed local repos.
- **`remember_fact`** — Appends facts to `MEMORY.md` for persistent knowledge.
- **`save_skill`** — Saves validated multi-step runbooks to `SKILLS.md`.
- **`web_search`** — Searches the public web for documentation and troubleshooting.
- **`wiki_read` / `wiki_search`** — Read-only access to wiki.home Markdown pages.

---

## 3. How It's Deployed & Wired Together

### Inference Routing (Tiered Strategy)

The orchestrator uses a **multi-tier routing** approach:

1. **Router model** (`qwen2.5-3b-router` on `orin-nano`) — Lightweight first-pass classifier that determines query complexity.
2. **Fast path** (`qwen2.5-coder-14b` on `z170n`) — Handles everyday queries and tool loops at high token rates.
3. **Heavy path** (32B-class model on `agx-orin`) — Escalates complex planning, multi-file code surgery, and vision tasks.

Recent commits show the orchestrator now features a **4-zone KV cache architecture** with thread lifecycle management and a context-aware `create_tool` gate, improving multi-turn conversation handling.

### Tool Execution Safety

The harness caps consecutive tool parse/lint errors at **2 retries** (commit `44e802c`), preventing runaway tool-call loops. Defensive JSON/Markdown parsing with error recovery was added in commit `e81bcd5`.

### Deployment Method

- **`z170n`** is configured via the Ansible playbook `homelab-iac/playbooks/z170n.yml`, which sets up the llama.cpp inference stack on the GTX 1080 Ti.
- **`agx-orin`** hardware details were gathered and saved to `inventory.json` via the `hardware_inve` tool during a prior session.
- All node inventory is tracked in `inventory.json` and `inventory.md`, updated via the `read_inventory` tool.

### Data Flow Summary

```
User Query
  → Router (orin-nano, 3B)
    → Fast path (z170n, 14B, port 8080)
    → Heavy path (agx-orin, 32B)
      → Vision tool (agx-orin, Qwen2.5-VL-7B)
  → Tool calls via ai-master registry
  → Response returned over LAN / Tailscale HTTPS
```

All inference stays **100% local**—no external API calls are made for model inference or vision analysis.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:58 PM EST.*
