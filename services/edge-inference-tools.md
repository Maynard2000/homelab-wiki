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

The homelab uses a **speed-vs-depth routing** model:

| Tier | Node | Use Case |
|:---|:---|:---|
| **Fast / Everyday** | `maynard` (GTX 1080 Ti, port 8080) | Routine queries, tool-call loops, high token throughput |
| **Deep / Complex** | `agx-orin` (32B-class model) | Multi-file code surgery, architectural planning, vision-language tasks |

The `ai-master` control plane (Intel Core i5) orchestrates routing decisions but never hosts heavy model weights or vector databases itself. It manages tool registries and state, delegating all GPU-intensive work to the appropriate tier.

### Netboot Staging Tool (`stage_netboot.py`)

A complementary lab-runner plugin for provisioning new nodes. It stages hands-free netboot profiles on the PXE server, supporting:

- **x86_64** — Ubuntu 24.04.5 autoinstall
- **arm64** — Alpine 3.24.4 diskless RAM mode (Raspberry Pi 4/5)

It communicates with the PXE server via `PXE_HOST` and `PXE_HTTP_PORT` from `config.py`, uses SSH key authentication (`SSH_KEY_PATH`, `SSH_USER`), and packages profiles as tarballs.

---

## 3. How It Is Deployed & Wired Together

### Infrastructure as Code

All worker services are provisioned declaratively via **Ansible playbooks** stored in `~/homelab-iac`. The playbooks are hardware-agnostic by design—they use:

- `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`)
- Filesystem UUIDs/labels (`UUID=...`)
- Capability checks (`command -v nvidia-smi`)

This ensures playbooks survive hardware upgrades, drive swaps, and node migrations without edits.

### Node Registration & Discovery

The `profile_infra.yaml` file in `homelab-iac` serves as the live inventory. Each node is registered with:

- **Endpoint details**: IP address, SSH port, FQDN (resolved from `${INVENTORY.*}` variables)
- **Hardware specs**: CPU model, RAM, accelerator (GPU), OS, init system, Docker availability
- **Role definitions**: `defined`, `detected`, `future`, `drift` states

For `maynard` specifically, the profile records its `x86_64` architecture, Intel i7-6700K CPU, GTX 1080 Ti accelerator, and the loaded model on port 8080.

### Data Flow Summary

```
User Query → ai-master (control plane)
                │
                ├─ Simple query → maynard:8080 (fast inference)
                │
                ├─ Complex reasoning → agx-orin (32B model)
                │
                └─ Image analysis → agx-orin (Qwen2.5-VL-7B via VISION_URL)
                        │
                        └─ lab-runner calls vision_analyze.py
                              → base64 encode → JSON POST → model response
```

### Key Ports & Endpoints

| Service | Port | Protocol | Notes |
|:---|:---|:---|:---|
| Fast inference (maynard) | 8080 | HTTP | GGUF model served via llama.cpp |
| Vision model (agx-orin) | Configured via `VISION_URL` | HTTPS (Tailscale) | Qwen2.5-VL-7B endpoint |
| PXE staging | `PXE_HTTP_PORT` | HTTP | Netboot profile delivery |

### Operational Principles

- **Search before reading**: The lab-runner follows a token-efficient investigation rule—`grep_repo` is called first to extract matching lines rather than sequentially reading entire files.
- **Budget telemetry**: Tool outputs include `[Pass X/Y · Context Z%]` headers; if context exceeds 60% or 2 passes remain, the agent stops calling tools and synthesizes immediately.
- **Git-committed state**: All playbooks and configurations are inspected and committed to Git before execution, providing full auditability and rollback capability.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:13 AM EST.*
