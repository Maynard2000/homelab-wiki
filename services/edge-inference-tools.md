# Edge Inference & Vision Tools

## Overview

The homelab's edge inference and vision capabilities are distributed across multiple nodes, with specialized hardware handling different tiers of workloads. The system follows a **local-first privacy** philosophy—all inference, vision analysis, and related services run 100% on the LAN and over Tailscale HTTPS, never touching external APIs. Two key components stand out: a **vision analysis tool** powered by Qwen2.5-VL-7B on the Jetson AGX Orin, and a **tiered inference strategy** that routes everyday queries to discrete-VRAM nodes while escalating complex reasoning to the AGX Orin's 32B-class model.

---

## 1. What Is Installed & Configured

| Component | Host | Model / Tool | Purpose |
|:---|:---|:---|:---|
| **Vision Analysis** | `agx-orin` | Qwen2.5-VL-7B | Image understanding—screenshots, diagrams, terminal captures |
| **Heavy Reasoning** | `agx-orin` | 32B reasoning model (e.g., Qwen4-35B-A3B-UD-IQ4_XS) | Complex planning, multi-file code surgery |
| **Fast Inference** | `maynard` (Z170N-Gaming-5) | Qwen GGUF models served on port 8080 | Everyday queries, tool loops at high token rates |
| **Lab-Runner Tool Registry** | `ai-master` | `vision_analyze.py`, `stage_netboot.py`, etc. | Python-based tool plugins invoked by the LLM agent |

The `maynard` node (Intel i7-6700K, NVIDIA GTX 1080 Ti) runs llama.cpp-style inference on port **8080**, currently loaded with `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. The AGX Orin handles the heavier vision-language and reasoning workloads.

---

## 2. What Each Service Does in Plain English

### Vision Analysis Tool (`vision_analyze.py`)

This is a **lab-runner plugin** that lets the LLM agent "see" images. When the agent needs to understand a terminal screenshot, a technical diagram, or any local image file, it calls `vision_analyze` with:

- **`image_path`** — a local file path to the image
- **`question`** (optional) — a natural-language question about the image

Under the hood, the tool:

1. Reads the image file from disk via `pathlib.Path`.
2. Encodes it as **base64** (via Python's `base64` and `io` modules).
3. Sends a JSON request to the **`VISION_URL`** endpoint (configured in `config.py`), which points to the Qwen2.5-VL-7B model running on `agx-orin`.
4. Returns the model's textual analysis back to the agent.

This means the agent can debug error messages from screenshots, interpret network diagrams, or read handwritten notes—all without any cloud API.

### Tiered Inference Strategy

The homelab follows a **right-sized inference** philosophy documented in the IaC README:

- **Everyday queries and tool loops** execute at high token rates on dedicated discrete VRAM (`z170n` / `maynard`). This node's GTX 1080 Ti handles fast, lightweight completions.
- **Complex planning and multi-file code surgery** escalate to a 32B reasoning model on `agx-orin`. The AGX Orin's unified memory architecture (32 GB shared) accommodates larger models that won't fit in consumer GPU VRAM.

This split ensures routine tasks don't waste the AGX Orin's capacity while still having access to deep reasoning when needed.

### Lab-Runner Tool Registry

The `lab-runner` on `ai-master` maintains a registry of Python tool plugins that the LLM agent can invoke. Each tool follows a consistent pattern:

- A `TOOL_NAME` constant for registration
- A `TOOL_DESC` string describing arguments and purpose
- Standard Python imports (`pathlib`, `json`, `urllib.request`, etc.)
- Configuration pulled from a shared `config.py` module

Other tools in the registry include `stage_netboot.py` (for PXE provisioning) and hardware discovery tools like `hardware_inventory` and `discover_nodes`, which serve as the sole source of truth for live hardware specs.

---

## 3. How It Is Deployed & Wired Together

### Node Topology

| Tier / Role | Hostname | Hardware | Key Ports |
|:---|:---|:---|:---|
| **Control Plane** | `ai-master` | Intel Core i5 | Lab-runner agent, tool registry |
| **Fast Inference** | `maynard` | i7-6700K + GTX 1080 Ti | `:8080` (GGUF model serving) |
| **Heavy Inference / Vision** | `agx-orin` | Jetson AGX Orin (32 GB unified) | Vision endpoint (`VISION_URL`), 32B model |

### Data Flow: Vision Analysis Request

```
Agent (ai-master)
  → lab-runner invokes vision_analyze.py
    → reads image via pathlib, encodes base64
      → POST JSON to VISION_URL (agx-orin)
        → Qwen2.5-VL-7B processes image + question
          → returns text analysis to agent
```

All traffic stays on the LAN or Tailscale HTTPS tunnel—no external API calls.

### Data Flow: Inference Routing

```
Agent (ai-master)
  → simple query → maynard:8080 (GTX 1080 Ti, fast tokens)
  → complex query → agx-orin (32B model, deep reasoning)
```

### Infrastructure as Code

All worker services are provisioned declaratively via **Ansible playbooks** (`~/homelab-iac`) and inspected/committed to Git before execution. The `profile_infra.yaml` file registers each node with its endpoint details (IP, SSH port, FQDN), hardware specs (CPU, memory, accelerator), and loaded models. Playbooks are written to be **hardware-agnostic**, using Ansible facts (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without edits.

The `ai-master` control plane itself holds only orchestration logic, tool registries, and state management—never heavy model weights or vector databases. This keeps the control plane lightweight and reproducible.

### Configuration Management

- **`config.py`** in `lab-runner` centralizes endpoint URLs (`VISION_URL`, `PXE_HOST`, `PXE_HTTP_PORT`, `SSH_KEY_PATH`, `SSH_USER`).
- **`profile_infra.yaml`** in `homelab-iac` tracks node registration status, hardware specs, and loaded models (e.g., `:8080 -> Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`).
- **`SKILLS.md`** documents operational rules including the token-efficient investigation rule (search before reading whole files, respect budget telemetry).

### Resilience & Privacy

Voice transcription, Great Sage DSP speech synthesis, semantic RAG search, and LLM inference all run 100% locally. The system is designed to remain fully functional even without internet connectivity, with Tailscale providing encrypted remote access when needed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 08:29 AM EST.*
