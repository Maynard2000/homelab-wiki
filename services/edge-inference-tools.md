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

The homelab follows a deliberate **speed-vs-depth** routing philosophy:

| Tier | Node | Hardware | Use Case |
|:---|:---|:---|:---|
| **Fast / Everyday** | `maynard` (Z170N-Gaming-5) | Intel i7-6700K + GTX 1080 Ti | High token-rate queries, tool loops, routine chat |
| **Deep / Complex** | `agx-orin` | Jetson AGX Orin (32B-class) | Multi-file code surgery, complex planning, vision-language tasks |

Everyday queries and tool loops execute at high token rates on dedicated discrete VRAM (`maynard`), while complex planning and multi-file code surgery escalate to a 32B reasoning model (`agx-orin`). This keeps latency low for routine work while preserving quality for hard problems.

### Lab-Runner Tool Registry

The `ai-master` node hosts the **control plane**—tool registries and state management, never heavy model weights or vector databases. Tools like `vision_analyze.py` and `stage_netboot.py` are Python plugins registered in the lab-runner framework. The agent invokes them by name; each tool declares its `TOOL_NAME` and `TOOL_DESC` so the LLM knows when and how to call it.

---

## 3. How It Is Deployed & Wired Together

### Network Topology & Ports

| Service | Endpoint | Port | Protocol |
|:---|:---|:---|:---|
| Fast inference (maynard) | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` | **8080** | HTTP (llama.cpp API) |
| Vision model (agx-orin) | Configured via `VISION_URL` in `config.py` | — | HTTPS (Tailscale) |
| PXE staging server | `PXE_HOST` / `PXE_HTTP_PORT` | — | HTTP |

All traffic stays on the LAN or tunnels through **Tailscale HTTPS**—no external API calls for inference, transcription, or RAG search.

### Deployment via Ansible

All worker services are provisioned declaratively via **Ansible playbooks** (`~/homelab-iac`). The `profile_infra.yaml` file defines each node's registered state, endpoint addresses, hardware specs, and roles. Key design principles from the IaC repo:

- **Hardware-agnostic playbooks:** Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades without edits.
- **Git-first workflow:** All playbooks are inspected and committed to Git before execution—reproducible infrastructure as code.
- **Drift detection:** The profile tracks whether each node's defined state matches detected state, flagging drift with reasons.

### Data Flow: Vision Analysis Request

```
Agent (ai-master)
  → calls vision_analyze(image_path, question)
    → reads image via pathlib, encodes base64
      → POST JSON to VISION_URL (agx-orin, Qwen2.5-VL-7B)
        → returns textual analysis to agent
```

### Data Flow: Inference Request

```
Agent (ai-master)
  → routes query by complexity
    → simple: POST to maynard:8080 (fast GGUF inference)
    → complex: escalate to agx-orin (32B reasoning model)
      → response returned to agent
```

### Tool Plugin Architecture

Each tool in `lab-runner/tools/` follows a consistent pattern:

1. **Declare metadata** — `TOOL_NAME` and `TOOL_DESC` strings that the LLM agent reads to decide when to invoke the tool.
2. **Import from `config.py`** — centralized endpoint URLs, paths, and credentials.
3. **Execute via standard library** — `urllib.request`, `subprocess`, `json`, etc. No heavy framework dependencies.

This keeps the tool registry lightweight and auditable—each plugin is a single Python file with clear inputs, outputs, and no hidden state.

---

## Summary

The edge inference stack is a **privacy-first, locally-hosted** system where:

- **`maynard`** handles fast, everyday inference on a GTX 1080 Ti at port 8080.
- **`agx-orin`** provides deep reasoning and vision-language capabilities via Qwen2.5-VL-7B and a 32B model.
- **`ai-master`** orchestrates everything through lab-runner tool plugins and Ansible-managed infrastructure.
- All communication stays on the LAN or Tailscale—zero cloud dependencies for inference workloads.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:06 AM EST.*
