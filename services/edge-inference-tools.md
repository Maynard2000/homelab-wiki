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

### `z170n` — GPU Inference Compute Node

- **Hardware:** Intel i7-6700K, NVIDIA GTX 1080 Ti (11 GB VRAM)
- **Role:** Serves as the **fast-path inference engine**. Everyday chat queries, tool-call loops, and lightweight reasoning are routed here for low-latency responses.
- **Inference Stack:** llama.cpp (or compatible GGUF server) on port **8080**, loaded with quantized Qwen models.
- **Playbook:** `homelab-iac/playbooks/z170n.yml` — an Ansible playbook titled *"Configure z170n GPU Inference Compute Node (llama.cpp + GTX 1080 Ti)"* that provisions the node's inference stack.

### `agx-orin` — Edge AI Node

- **Hardware:** NVIDIA Xavier CPU, NVIDIA Orin GPU, 12 GB DDR4, 128 GB eMMC, Tensor Processing Unit (TPU) for AI acceleration.
- **Role:** Handles **heavy reasoning** (32B-class models) and **vision-language tasks** (Qwen2.5-VL-7B). The TPU provides dedicated AI inference acceleration.
- **Form Factor:** Compact edge-computing device, 12V input, Ethernet + USB + HDMI + camera interfaces.

### Tool Registry (`ai-master`)

The lab-runner tool registry on `ai-master` exposes Python-based tool plugins that the LLM agent can invoke during conversation:

- **`vision_analyze.py`** — Sends images to the AGX Orin's vision model for analysis.
- **`stage_netboot.py`** — Stages hands-free netboot profiles on the PXE server.
- **`read_inventory`** — Lists all known cluster machines, IPs, OS, hardware, RAM, and GPUs from `inventory.json`.
- **`fetch_url`** — Fetches and extracts readable plain text from HTTP/HTTPS URLs.
- **`git_sync`** — Stages, commits, and pushes changes in allowed local repos.
- **`remember_fact`** — Appends facts to `MEMORY.md`.
- **`save_skill`** — Appends validated runbooks to `SKILLS.md`.
- **`web_search`** — Searches the public web for documentation and troubleshooting.
- **`wiki_read` / `wiki_search`** — Read-only access to wiki.home Markdown pages.

---

## 3. How It's Wired Together

### Tiered Inference Routing

The orchestrator implements a **tiered model routing** strategy:

1. **Router model** (`qwen2.5-3b-router` on `orin-nano`) — lightweight first-pass classification.
2. **Fast inference** (`qwen2.5-coder-14b` on `z170n`) — handles everyday queries and tool loops.
3. **Heavy reasoning** (32B-class on `agx-orin`) — escalates complex multi-file code surgery and planning tasks.

Recent commits show the orchestrator now features a **4-zone KV cache architecture**, thread lifecycle management, and a context-aware `create_tool` gate. The harness caps consecutive tool parse/lint errors at **2 retries** to prevent runaway loops.

### Data Flow

- User query arrives → router model classifies complexity → routed to `z170n` (fast) or `agx-orin` (heavy).
- If the query involves an image, the agent invokes `vision_analyze.py`, which forwards the image to the AGX Orin's Qwen2.5-VL-7B endpoint.
- Tool calls are parsed from the LLM's output, validated, and executed by the lab-runner on `ai-master`.
- All traffic stays on the LAN / Tailscale mesh—no external API calls.

### Deployment

- **`z170n`** is provisioned via the Ansible playbook `homelab-iac/playbooks/z170n.yml`.
- **`agx-orin`** hardware details are tracked in `inventory.json` and were gathered via the `hardware_inve` tool during a recent inventory update (commit `258626f`).
- Wiki guard tooling (`_wiki_guard`) enforces max 4-column mobile table formatting and centralized path/Markdown linting with error recovery.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:52 PM EST.*
