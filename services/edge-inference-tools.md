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

## 2. What Each Service Does in Plain English

### Vision Analysis Tool (`vision_analyze.py`)

This is a **lab-runner plugin** that lets the LLM agent "see" images. When the agent needs to understand a terminal screenshot, a technical diagram, or any visual input, it invokes this tool. The tool sends the image to the Qwen2.5-VL-7B model running on the AGX Orin, which returns a structured text description. This keeps all image data local—no cloud vision APIs are ever called.

### Tiered Inference Strategy

The homelab uses a **multi-tier routing** approach:

- **Tier 1 — Fast everyday queries:** Routed to `z170n` (GTX 1080 Ti, 11 GB VRAM) running Qwen GGUF models via llama.cpp on port 8080. This handles simple Q&A, code snippets, and routine tool-loop calls at high token throughput.
- **Tier 2 — Heavy reasoning:** Escalated to `agx-orin`, which runs a 32B-class model (e.g., Qwen4-35B-A3B-UD-IQ4_XS) for complex planning, multi-file refactoring, and tasks requiring deep context.

The orchestrator's recent **4-zone KV cache architecture** (commit `350d283`) manages context windows across these tiers, with thread lifecycle controls and a context-aware `create_tool` gate that decides which model tier handles each request.

### Lab-Runner Tool Registry

The `ai-master` node hosts a registry of Python-based tool plugins that the LLM agent can invoke during conversations. Key tools include:

- **`vision_analyze.py`** — Sends images to the AGX Orin's vision model for description.
- **`stage_netboot.py`** — Stages hands-free netboot profiles on the PXE server.
- **`fetch_url`** — Fetches and extracts readable plain text from HTTP/HTTPS URLs.
- **`git_sync`** — Stages, commits, and pushes changes in allowed local repos.
- **`read_inventory`** — Lists all known cluster machines from `inventory.json`.
- **`remember_fact`** — Appends facts to `MEMORY.md` for persistent knowledge.
- **`save_skill`** — Saves validated multi-step runbooks to `SKILLS.md`.
- **`web_search`** — Searches the public web for documentation and troubleshooting.
- **`wiki_read` / `wiki_search`** — Read-only access to wiki.home Markdown pages.

### Harness Error Handling

Recent commits added defensive parsing and error recovery to the harness layer:

- **Tool parse/lint error cap** (commit `44e802c`): Consecutive tool parse or lint errors are capped at **2 retries** before the harness gives up, preventing infinite retry loops.
- **Defensive JSON/Markdown parsing** (commit `e81bcd5`): The harness now includes fallback parsing logic to handle malformed tool output gracefully.

---

## 3. How It Is Deployed & Wired Together

### `z170n` — GPU Inference Node

The `z170n` node is configured via the Ansible playbook `homelab-iac/playbooks/z170n.yml`, which sets up:

- **llama.cpp** serving Qwen GGUF models on **port 8080**
- CUDA drivers and GPU libraries for the **GTX 1080 Ti**
- The node is addressed as `z170n` in the Ansible inventory

### `agx-orin` — Edge AI Node

The AGX Orin runs heavier models natively. Based on inventory data, its hardware includes:

- **CPU:** NVIDIA Xavier
- **GPU:** NVIDIA Orin with Tensor Processing Unit (TPU) for AI inference
- **Memory:** 12 GB DDR4
- **Storage:** 128 GB eMMC
- **OS:** Linux (edge computing form factor)

The AGX Orin hosts both the Qwen2.5-VL-7B vision model and the 32B-class reasoning model.

### Data Flow

1. **User query** arrives at the orchestrator (via the harness).
2. **Router model** (e.g., `qwen2.5-3b-router`) classifies the request complexity.
3. **Simple queries** → routed to `z170n` port 8080 for fast inference.
4. **Complex/vision queries** → escalated to `agx-orin` for heavy reasoning or image analysis.
5. **Tool invocations** (e.g., `vision_analyze.py`) are dispatched from `ai-master`'s lab-runner registry.
6. **KV cache zones** (4-zone architecture) manage context windows across model switches, with thread lifecycle controls ensuring clean state transitions.

### Recent Infrastructure Changes

| Commit | Area | Change |
|:---|:---|:---|
| `350d283` | Orchestrator | 4-zone KV cache, thread lifecycle, `create_tool` gate |
| `44e802c` | Harness | Cap consecutive tool errors at 2 retries |
| `e81bcd5` | Harness | Defensive tool JSON/Markdown parsing |
| `258626f` | Inventory | Updated discovered node inventory state |

---

> **Maintenance note:** This page will be updated with exact IP addresses once the Canonical Git Files include the full node inventory mapping. Run `read_inventory` to retrieve current IP assignments.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:39 AM EST.*
