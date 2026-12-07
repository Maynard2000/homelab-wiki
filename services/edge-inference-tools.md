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

| Tier | Node | Use Case |
|:---|:---|:---|
| **Fast / Everyday** | `maynard` (Z170N-Gaming-5) | High token-rate queries, tool loops, routine Q&A |
| **Heavy / Complex** | `agx-orin` | Multi-file code surgery, complex planning, 32B-class reasoning |

Everyday queries and tool loops execute at high token rates on dedicated discrete VRAM (`z170n`), while complex planning and multi-file code surgery escalate to a 32B reasoning model (`agx-orin`). This split keeps latency low for routine work while preserving depth for hard problems.

### Stage Netboot Tool (`stage_netboot.py`)

A companion lab-runner plugin for provisioning bare-metal nodes. It stages hands-free netboot profiles on the PXE server, supporting:

- **x86_64** — Ubuntu 24.04.5 autoinstall
- **arm64** — Alpine 3.24.4 diskless RAM mode for Raspberry Pi 4/5

It accepts a `hostname` and `arch` argument, then uses `subprocess` and `tarfile` to prepare the boot artifacts. Configuration comes from `config.py` keys: `PXE_HOST`, `PXE_HTTP_PORT`, `SSH_KEY_PATH`, and `SSH_USER`.

---

## 3. How It Is Deployed & Wired Together

### Node Topology

| Tier / Role | Hostname | Hardware | Key Port |
|:---|:---|:---|:---|
| **Control Plane** | `ai-master` | Intel Core i5 | — |
| **Fast Inference** | `maynard` | i7-6700K, GTX 1080 Ti | `:8080` |
| **Heavy Inference / Vision** | `agx-orin` | Jetson AGX Orin (32 GB unified) | Vision endpoint |

### Data Flow

```
User Query
    │
    ▼
ai-master (lab-runner agent)
    │
    ├──► Simple query ──► maynard:8080 (Qwen GGUF, fast tokens)
    │
    ├──► Complex query ──► agx-orin (32B reasoning model)
    │
    └──► Image analysis ──► agx-orin (Qwen2.5-VL-7B via VISION_URL)
```

1. **`ai-master`** hosts the lab-runner agent and tool registry (`vision_analyze.py`, `stage_netboot.py`, etc.). It never stores heavy model weights or vector databases—it is purely orchestration.
2. **`maynard`** serves GGUF-quantized models on port **8080**. The `profile_infra.yaml` inventory confirms the loaded model: `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.
3. **`agx-orin`** runs both the vision-language model (Qwen2.5-VL-7B) and the heavier reasoning model. The `vision_analyze.py` tool reaches it via the `VISION_URL` configured in `config.py`.

### Infrastructure as Code

All worker services are provisioned declaratively via **Ansible playbooks** in `~/homelab-iac`. The `profile_infra.yaml` file serves as the node inventory, recording hardware specs, roles, and loaded models per host. Playbooks are written to be **hardware-agnostic**, using `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`) and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades and node migrations without edits.

### Privacy & Network

All inference traffic stays on the **LAN** or over **Tailscale HTTPS**. Voice transcription, semantic RAG search, and LLM inference run 100% locally—no external API calls. The `VISION_URL` and inference endpoints resolve to LAN or Tailscale addresses, ensuring sensitive data (screenshots, code, diagrams) never leaves the network.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:25 PM EST.*
