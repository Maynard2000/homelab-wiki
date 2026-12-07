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
| **Fast / Everyday** | `maynard` (GTX 1080 Ti, discrete VRAM) | High token-rate queries, tool loops, routine Q&A |
| **Deep / Complex** | `agx-orin` (32B-class model) | Multi-file code surgery, complex planning, vision-language tasks |

Everyday queries hit `maynard`'s port **8080** endpoint for speed. When the agent needs deeper reasoning or vision capabilities, it escalates to `agx-orin`. This split keeps latency low for common tasks while preserving quality for hard problems.

### Lab-Runner Tool Registry

The `ai-master` node hosts the **control plane**—tool registries, state management, and orchestration logic. It never stores heavy model weights or vector databases. Tools like `vision_analyze.py` and `stage_netboot.py` are Python plugins registered in the lab-runner framework, each declaring a `TOOL_NAME` and `TOOL_DESC` that the LLM agent can discover and invoke.

---

## 3. How It Is Deployed & Wired Together

### Data Flow: Vision Analysis

```
Agent (ai-master)
  → vision_analyze.py reads image from disk
  → base64-encodes the image
  → HTTP POST to VISION_URL (agx-orin, Qwen2.5-VL-7B)
  → Returns text analysis to agent
```

The `VISION_URL` is configured in `config.py` and points to the AGX Orin's inference endpoint. All traffic stays on the LAN or Tailscale HTTPS tunnel—no external API calls.

### Data Flow: Inference Requests

```
Agent (ai-master)
  → Fast path: HTTP to maynard:8080 (Qwen GGUF, llama.cpp)
  → Deep path: HTTP to agx-orin (32B reasoning model)
```

The `profile_infra.yaml` inventory file confirms `maynard` is registered with its endpoint address, SSH port, and FQDN resolved from the inventory variables. The loaded model is recorded as `:8080 -> Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.

### Deployment via Ansible

All worker services are provisioned declaratively via **Ansible playbooks** in `~/homelab-iac`. The playbooks are hardware-agnostic by design:

- They use `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) rather than hardcoded values.
- Filesystem references use UUIDs/labels (`UUID=...`) so drive swaps don't break configs.
- Capability checks like `command -v nvidia-smi` detect GPU availability at runtime.

This means playbooks survive hardware upgrades, drive swaps, and node migrations without edits.

### Node Hardware Summary

| Node | CPU | GPU | Role |
|:---|:---|:---|:---|
| `ai-master` | Intel Core i5 | — | Control plane, tool registry, orchestration |
| `maynard` (Z170N-Gaming-5) | Intel i7-6700K @ 4.00GHz | NVIDIA GTX 1080 Ti | Fast inference on port 8080 |
| `agx-orin` | ARM (Jetson AGX Orin) | Integrated (32GB unified) | Vision-language + deep reasoning |

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `lab-runner/tools/vision_analyze.py` | Vision analysis plugin—reads image, base64-encodes, POSTs to `VISION_URL` |
| `lab-runner/config.py` | Defines `VISION_URL`, `PXE_HOST`, `PXE_HTTP_PORT`, SSH credentials |
| `homelab-iac/profile_infra.yaml` | Node inventory with hardware specs, endpoints, and loaded models |
| `homelab-iac/README.md` | Architecture documentation and design principles |

---

## Summary

The edge inference stack is a clean separation of concerns: `ai-master` orchestrates, `maynard` handles speed, and `agx-orin` handles depth and vision. Everything is provisioned through Ansible, documented in Git, and locked to local-only networking. The vision tool is a straightforward Python plugin that bridges the agent's text-based reasoning with visual understanding—no cloud, no external dependencies, just a base64-encoded image POSTed to a local model endpoint.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:46 PM EST.*
