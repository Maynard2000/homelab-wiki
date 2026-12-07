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

The homelab uses a **speed-vs-depth** routing model:

| Tier | Node | Use Case |
|:---|:---|:---|
| **Fast / Everyday** | `maynard` (GTX 1080 Ti, discrete VRAM) | High-token-rate queries, tool loops, routine Q&A |
| **Deep / Complex** | `agx-orin` (32B-class model) | Multi-file code surgery, complex planning, vision-language tasks |

Everyday queries hit `maynard`'s port 8080 endpoint for low-latency responses. When the agent detects a task requiring deeper reasoning—multi-step planning, architectural decisions, or vision analysis—it escalates to the AGX Orin's larger model.

### Supporting Tools

The lab-runner tool registry also includes utilities like `stage_netboot.py`, which stages hands-free PXE netboot profiles (Ubuntu 24.04.5 autoinstall for x86_64, Alpine 3.24.4 diskless RAM mode for Raspberry Pi 4/5 arm64). While not inference-related, it demonstrates the same plugin architecture: a Python script with a `TOOL_NAME`, `TOOL_DESC`, and a `main` function that the agent can invoke.

---

## 3. How It Is Deployed & Wired Together

### Node Topology

From `homelab-iac/profile_infra.yaml`, the `maynard-Z170N-Gaming-5` node is registered with:

- **CPU:** Intel Core i7-6700K @ 4.00GHz
- **Accelerator:** NVIDIA GeForce GTX 1080 Ti
- **Arch:** x86_64
- **Loaded model:** `:8080 -> Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

The inference endpoint is resolved via `${INVENTORY.maynard-Z170N-Gaming-5.ip}` and exposed on SSH port and FQDN from the inventory. The model is served on **port 8080** using a GGUF-format quantized model split across two shards.

### Provisioning via Ansible

All worker services are provisioned declaratively via Ansible playbooks in `~/homelab-iac`. The IaC repository is the **control plane**—it manages tool registries and state but never stores heavy model weights or vector databases. Playbooks are written to be **hardware-agnostic**, using `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks like `command -v nvidia-smi` so they survive hardware upgrades and node migrations without edits.

### Data Flow Summary

```
Agent (ai-master)
  │
  ├─► vision_analyze.py ──► VISION_URL (agx-orin, Qwen2.5-VL-7B)
  │       [base64 image → JSON request → text response]
  │
  ├─► Fast inference ──► maynard:8080 (Qwen4-35B GGUF, GTX 1080 Ti)
  │       [everyday queries, tool loops]
  │
  └─► Deep reasoning ──► agx-orin (32B model)
          [complex planning, multi-file surgery]
```

All traffic stays on the LAN or Tailscale HTTPS tunnel. No external API calls are made for inference or vision tasks. The `config.py` module on `ai-master` holds the endpoint URLs (`VISION_URL`, `PXE_HOST`, etc.), keeping the tool scripts themselves portable and configuration-driven.

### Key Design Principles

| Principle | Implementation |
|:---|:---|
| **Local-first privacy** | All inference runs on-LAN; no cloud APIs |
| **Hardware-agnostic IaC** | Ansible facts, UUIDs, capability checks |
| **Right-sized inference** | Fast VRAM for routine, 32B for depth |
| **Plugin architecture** | Python tools with `TOOL_NAME`/`TOOL_DESC` registry |
| **Git-committed state** | Playbooks inspected and committed before execution |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:39 AM EST.*
