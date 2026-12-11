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

A Python tool plugin registered in the lab-runner tool registry on `ai-master`. When the LLM agent needs to interpret an image—whether a screenshot, a network diagram, or a terminal capture—it invokes this tool. The tool sends the image payload to the AGX Orin, which runs **Qwen2.5-VL-7B** to produce a structured textual description. This keeps all image data on the LAN.

### Tiered Inference Strategy

- **Tier 1 (Fast):** Everyday queries, tool-call loops, and short completions are routed to `z170n` on port 8080. The GTX 1080 Ti's 11 GB VRAM handles quantized GGUF models at high token throughput.
- **Tier 2 (Heavy):** Complex multi-step reasoning, multi-file code surgery, and long-context tasks escalate to the AGX Orin's 32B-class model, which has the memory bandwidth and unified memory to handle larger parameter counts.

### Tool Registry & Agent Plugins

The `ai-master` node hosts the lab-runner tool registry—a collection of Python scripts the LLM agent can invoke as callable tools. Key tools include:

- **`vision_analyze.py`** — delegates image understanding to the AGX Orin
- **`stage_netboot.py`** — stages hands-free netboot profiles on the PXE server
- **`read_inventory`** — lists all cluster machines, IPs, OS, hardware, RAM, and GPUs from `inventory.json`
- **`git_sync`** — stages, commits, and pushes changes in allowed local repos (`raphael` or `homelab-iac`)
- **`remember_fact`** / **`save_skill`** — persist knowledge to `MEMORY.md` and `SKILLS.md`
- **`wiki_read`** / **`wiki_search`** — read-only access to the wiki at `http://wiki.home`
- **`fetch_url`** — extracts readable plain text from HTTP/HTTPS URLs
- **`web_search`** — searches the public web for documentation and troubleshooting

### Node Identity Notes

Per infrastructure rule **INF-002**, `jetson-orin` in `ARCHITECTURE.md` is the same physical node as `agx-orin` in `inventory.json`. Both describe an NVIDIA Jetson AGX Orin edge AI worker. Per rule **INF-001**, prefer `read_inventory` over `ARCHITECTURE.md` when node specs conflict, since inventory reflects live discovery.

---

## 3. How It Is Deployed & Wired Together

### Data Flow

1. **User query** arrives at the LLM agent (hosted on `ai-master`).
2. The agent evaluates complexity:
   - Simple queries → forwarded to `z170n:8080` (llama.cpp server) for fast inference.
   - Complex queries → forwarded to `agx-orin` for 32B-class reasoning.
   - Image inputs → routed to `vision_analyze.py`, which calls the AGX Orin's Qwen2.5-VL-7B endpoint.
3. Results stream back through the agent to the user.

### Network & Security

- All inference traffic stays on the **LAN** or **Tailscale** overlay—no external API calls.
- The `z170n` inference server listens on **port 8080** (HTTP).
- The AGX Orin exposes its inference endpoints on the LAN; exact port assignments should be verified via `inventory.json` or live service inspection.

### Deployment Method

- **`homelab-iac`** repository manages infrastructure-as-code, including PI routing, tool registries, and state management. Per the repo README, it explicitly **never stores heavy model weights or vector databases**—those live on the nodes themselves.
- Tool plugins are Python scripts in the lab-runner registry on `ai-master`, invoked by the agent at runtime.
- Node provisioning and netboot staging are handled via `stage_netboot.py` and the PXE server.

### Recent Changes (Git Log)

Recent commits have focused on **tool safety and telemetry**:

- `reset_sandbox` was added as a verified tool for immutable overlayroot resets, wired into the mutating-tools confirmation gate.
- `create_tool` received hardened fence/think stripping and syntax retry logic.
- `pi4-worker-01` was renamed to `worker-01` in telemetry metadata, triage, and inventory.
- A 180-second background hang-watchdog was wired into task heartbeats and the ticket engine.

---

## Quick Reference

| Node | Role | Key Service |
|:---|:---|:---|
| `agx-orin` | Vision + heavy reasoning | Qwen2.5-VL-7B, 32B model |
| `z170n` | Fast inference | llama.cpp on `:8080` |
| `ai-master` | Agent + tool registry | Lab-runner, Python plugins |

> **Action item:** Populate exact IPv4 addresses by running `read_inventory` and updating this page. The Canonical Git Files do not currently contain static IP mappings for these nodes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:36 PM EST.*
