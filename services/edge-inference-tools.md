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

### `z170n` — Fast Inference Node

- **Hardware:** Intel i7-6700K CPU, NVIDIA GTX 1080 Ti (11 GB VRAM).
- **Role:** Serves as the everyday workhorse. When the orchestrator routes a query that doesn't need deep reasoning or vision, it hits `z170n`'s llama.cpp server on port **8080**.
- **Model:** Currently loaded with `Qwen4-35B-A3B-UD-IQ4_XS` (a Mixture-of-Experts model quantized to IQ4_XS, split across 2 GGUF shards). This model balances quality and speed for routine tool-loop calls.
- **Deployment:** Configured via the Ansible playbook `homelab-iac/playbooks/z170n.yml`, which sets up the GPU inference compute node (llama.cpp + GTX 1080 Ti).

### `agx-orin` — Vision & Heavy Reasoning Node

- **Hardware:** NVIDIA Xavier CPU, NVIDIA Orin GPU, 12 GB DDR4, 128 GB eMMC, with a dedicated Tensor Processing Unit (TPU) for AI inference.
- **Role:** Handles two tiers of work:
  - **Vision analysis** via Qwen2.5-VL-7B — processes screenshots, diagrams, and terminal captures.
  - **Heavy reasoning** via a 32B-class model — reserved for complex planning, multi-file code surgery, and tasks that exceed what the 1080 Ti can handle efficiently.
- **Edge AI:** The TPU provides dedicated AI acceleration, making this node well-suited for inference tasks that benefit from specialized silicon.

### Tool Registry (`ai-master`)

The orchestrator on `ai-master` maintains a registry of Python-based tool plugins that the LLM agent can invoke during conversations:

- **`vision_analyze.py`** — Sends images to the AGX Orin's vision model for analysis.
- **`stage_netboot.py`** — Stages hands-free netboot profiles on the PXE server.
- **`read_inventory`** — Lists all known cluster machines, their IPs, OS, hardware, RAM, and GPUs from `inventory.json`.
- **`fetch_url`** — Fetches and extracts readable plain text from HTTP/HTTPS URLs.
- **`git_sync`** — Stages, commits, and pushes changes in allowed local repos.
- **`remember_fact`** — Appends facts to `MEMORY.md`.
- **`save_skill`** — Appends validated runbooks to `SKILLS.md`.
- **`web_search`** — Searches the public web for documentation and troubleshooting info.
- **`wiki_read` / `wiki_search`** — Read-only access to wiki.home Markdown pages.

---

## 3. How It's Wired Together

### Inference Routing

The orchestrator uses a **tiered routing strategy**:

1. **Simple queries** → routed to `z170n` (port 8080) for fast token generation.
2. **Complex reasoning** → escalated to `agx-orin` for 32B-class model inference.
3. **Vision/image tasks** → sent to `agx-orin`'s Qwen2.5-VL-7B endpoint.

### Recent Architecture Changes

Per recent commits, the orchestrator now features:

- **4-zone KV cache architecture** — Manages context windows across multiple zones for efficient memory use.
- **Thread lifecycle management** — Controls how conversation threads are created, maintained, and torn down.
- **Context-aware `create_tool` gate** — Intelligently decides when to invoke tools based on conversation context.
- **Tool error capping** — Consecutive tool parse/lint errors are capped at 2 retries (commit `44e802c`), preventing runaway error loops.

### Deployment

- **`z170n`** is provisioned via `homelab-iac/playbooks/z170n.yml` (Ansible).
- **`agx-orin`** hardware details are tracked in `inventory.json` and managed through the `hardware_inve` tool.
- **Tool plugins** live on `ai-master` and are registered in the lab-runner tool registry.

---

## Summary

The edge inference stack is a two-tier local-first system: `z170n` handles everyday fast inference with its GTX 1080 Ti, while `agx-orin` provides specialized vision analysis and heavy reasoning with its TPU-equipped Orin GPU. The orchestrator on `ai-master` routes requests intelligently, manages tool invocations, and keeps everything running on the LAN—no cloud APIs required.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:06 PM EST.*
