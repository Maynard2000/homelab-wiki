# Edge Inference & Vision Tools

## Overview

The homelab's edge inference and vision capabilities are distributed across multiple nodes, with specialized hardware handling different tiers of workloads. The system follows a **local-first privacy** philosophy—all inference, vision analysis, and related services run 100% on the LAN and over Tailscale HTTPS, never touching external APIs. Two key components stand out: a **vision analysis tool** powered by Qwen2.5-VL-7B on the Jetson AGX Orin, and a **tiered inference strategy** that routes everyday queries to discrete-VRAM nodes while escalating complex reasoning to the AGX Orin's 32B-class model.

---

## 1. What Is Installed & Configured

| Component | Host | Model / Tool | Purpose |
|:---|:---|:---|:---|
| **Vision Analysis** | `agx-orin` | Qwen2.5-VL-7B | Image understanding—screenshots, diagrams, terminal captures |
| **Heavy Reasoning** | `agx-orin` | 32B reasoning model (e.g., Qwen4-35B-A3B-UD-IQ4_XS) | Complex planning, multi-file code surgery |
| **Fast Inference** | `z170n` | Qwen GGUF models served on port 8080 | Everyday queries, tool loops at high token rates |
| **Lab-Runner Tool Registry** | `ai-master` | `vision_analyze.py`, `stage_netboot.py`, etc. | Python-based tool plugins invoked by the LLM agent |

The `z170n` node (Intel i7-6700K, NVIDIA GTX 1080 Ti) runs llama.cpp-style inference on port **8080**, currently loaded with `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. The AGX Orin handles the heavier vision-language and reasoning workloads.

---

## 2. What Each Service Does in Plain English

### Vision Analysis Tool (`vision_analyze.py`)

This is a **lab-runner plugin** that lets the LLM agent "see" images. When the agent needs to understand a terminal screenshot, a technical diagram, or any visual input, it invokes this tool. The tool sends the image to the Qwen2.5-VL-7B model running on the AGX Orin, which returns a structured text description. This keeps all image processing local—no cloud vision APIs are ever called.

### Tiered Inference Strategy

The homelab uses a **multi-tier routing** approach:

- **Tier 1 – Fast/Everyday**: The `z170n` node (GTX 1080 Ti, 11 GB VRAM) serves smaller Qwen GGUF models at high token throughput. This handles routine queries, tool-call loops, and lightweight reasoning.
- **Tier 2 – Heavy Reasoning**: The `agx-orin` (Jetson AGX Orin, 32 GB unified memory) runs larger models like Qwen4-35B-A3B-UD-IQ4_XS for complex multi-step planning, code surgery, and vision-language tasks.

The orchestrator routes requests based on task complexity, keeping fast queries on the GPU node and escalating only when needed.

### Lab-Runner Tool Registry

The `ai-master` node hosts a collection of Python-based tool plugins that the LLM agent can invoke during conversations. Key tools include:

- **`vision_analyze.py`** – Sends images to the AGX Orin for description
- **`stage_netboot.py`** – Stages hands-free netboot profiles on the PXE server
- **`fetch_url`** – Fetches and extracts readable plain text from HTTP/HTTPS URLs
- **`git_sync`** – Stages, commits, and pushes changes in allowed local repos
- **`read_inventory`** – Lists all known cluster machines, IPs, OS, hardware, RAM, and GPUs
- **`remember_fact`** – Appends bullet points to MEMORY.md
- **`save_skill`** – Appends validated multi-step runbooks to SKILLS.md
- **`web_search`** – Searches the public web for documentation and troubleshooting
- **`wiki_read` / `wiki_search`** – Read-only access to wiki.home Markdown pages

---

## 3. How It Is Deployed & Wired Together

### Deployment via Ansible

The `z170n` inference node is configured through the Ansible playbook `homelab-iac/playbooks/z170n.yml`, which sets up:

- **llama.cpp** server binary compiled with CUDA support for the GTX 1080 Ti
- **GGUF model files** stored locally and served on port **8080**
- **Systemd service** to keep the inference server running persistently

### Network Topology

All inference traffic stays on the LAN or Tailscale mesh:

- The orchestrator (on `ai-master`) sends API requests to `z170n:8080` for fast inference
- Vision and heavy reasoning requests route to `agx-orin` on its local inference port
- No external API calls are made for any inference workload

### Tool Invocation Flow

1. User sends a message to the LLM agent via the harness
2. The orchestrator determines which model tier to use based on task complexity
3. If the agent needs to use a tool (e.g., analyze an image), it calls the appropriate Python plugin from the lab-runner registry
4. The plugin executes, communicates with the relevant inference node, and returns structured results
5. The agent incorporates the results into its response

### Recent Improvements

Recent commits have added a **4-zone KV cache architecture** with thread lifecycle management and a context-aware `create_tool` gate, improving how the orchestrator manages concurrent inference sessions and tool invocations. The harness now caps consecutive tool parse/lint errors at 2 retries to prevent runaway loops.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:33 AM EST.*
