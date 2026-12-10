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

The homelab splits LLM work into two tiers to balance speed and depth:

- **Fast tier (`z170n`):** Everyday queries, tool-call loops, and lightweight chat run on the GTX 1080 Ti at high token rates. This node is the workhorse for routine interactions—no need to wake the AGX Orin for a simple question.
- **Heavy tier (`agx-orin`):** Complex planning, multi-file code surgery, and vision-language tasks escalate to the AGX Orin's 32B-class model. The Orin's unified memory architecture handles larger context windows and multimodal inputs that wouldn't fit comfortably on the 1080 Ti's 11 GB VRAM.

### Vision Analysis Tool

The `vision_analyze.py` tool on `ai-master` sends images (screenshots, diagrams, terminal captures) to the AGX Orin's Qwen2.5-VL-7B model for local image understanding. This keeps all visual data on the LAN—no cloud OCR or external vision APIs.

### Tool Registry & Agent Plugins

The `ai-master` control plane hosts a registry of Python-based tool plugins that the LLM agent can invoke during task execution. Key tools include:

- **`vision_analyze.py`** — delegates image understanding to the AGX Orin
- **`stage_netboot.py`** — stages hands-free netboot profiles on the PXE server
- **`read_inventory`** — lists all known cluster machines, their IPs, OS, hardware, RAM, and GPUs from `inventory.json`
- **`fetch_url`** — fetches and extracts readable plain text from HTTP/HTTPS URLs
- **`git_sync`** — stages, commits, and pushes changes in allowed local repos (`raphael` or `homelab-iac`)
- **`remember_fact`** / **`save_skill`** — appends facts to `MEMORY.md` or validated runbooks to `SKILLS.md`
- **`wiki_read`** / **`wiki_search`** — read-only access to wiki.home Markdown pages
- **`web_search`** — searches the public web for documentation, releases, or troubleshooting info

### Local-First Privacy Services

Beyond inference, the homelab runs several privacy-sensitive services entirely on the LAN and Tailscale HTTPS:

- **Voice transcription** — local speech-to-text
- **Great Sage DSP speech synthesis** — local text-to-speech
- **Semantic RAG search** — local vector/embedding search over homelab knowledge

---

## 3. How It's Deployed & Wired Together

### Infrastructure as Code

All worker services are provisioned declaratively via **Ansible playbooks** stored in `~/homelab-iac`. The workflow is:

1. **Inspect & commit** — playbook changes are reviewed and committed to Git before execution
2. **Execute** — Ansible applies the declarative state to target nodes
3. **Verify** — post-deployment checks confirm services are running correctly

### Data Flow

```
User Query
    │
    ▼
ai-master (Control Plane)
    │
    ├──► z170n:8080 (Fast Inference — everyday queries)
    │
    ├──► agx-orin (Heavy Reasoning — 32B model)
    │         │
    │         └──► Qwen2.5-VL-7B (Vision Analysis)
    │
    └──► Tool Plugins (vision_analyze.py, stage_netboot.py, etc.)
```

- **`ai-master`** acts as the control plane—it never holds heavy model weights or vector databases. It routes requests, manages tool invocations, and maintains state.
- **`z170n`** serves as the fast inference node, running GGUF models on port 8080 via llama.cpp-style serving.
- **`agx-orin`** handles the heavy lifting—both text reasoning (32B-class) and vision-language tasks (Qwen2.5-VL-7B).

### Recent Changes

Recent commits have focused on hardening the tool ecosystem:

- **`reset_sandbox`** tool added with a mutating-tools confirmation gate and inventory verification
- **`create_tool`** hardened with fence/think stripping and syntax retry logic
- **180s background hang-watchdog** wired into task heartbeats and the ticket engine
- **`pi4-worker-01` renamed to `worker-01`** across telemetry metadata, triage, and inventory

### Key Ports & Endpoints

| Service | Node | Port |
|:---|:---|:---|
| Fast Inference (llama.cpp) | `z170n` | 8080 |
| Wiki | `wiki.home` | 80 (HTTP) |

> **Note:** Additional ports for the AGX Orin inference server and other services are not specified in the current Canonical Git Files. Use `read_inventory` or check Ansible playbooks in `homelab-iac` for authoritative port mappings.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:19 PM EST.*
