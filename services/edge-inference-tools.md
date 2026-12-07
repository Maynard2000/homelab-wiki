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
| **Heavy / Reasoning** | `agx-orin` | Jetson AGX Orin (32B-class models) | Complex planning, multi-file code surgery, vision-language tasks |

Everyday queries and tool loops execute at high token rates on dedicated discrete VRAM (`maynard`), while complex planning and multi-file code surgery escalate to a 32B reasoning model (`agx-orin`). This keeps latency low for routine work while reserving the AGX Orin's larger context and multimodal capabilities for tasks that genuinely need them.

### Lab-Runner Tool Registry

The `ai-master` control plane hosts a registry of Python-based tool plugins that the LLM agent can invoke. Each tool follows a consistent pattern:

- A `TOOL_NAME` constant (e.g., `"vision_analyze"`, `"stage_netboot"`).
- A `TOOL_DESC` string describing arguments and purpose.
- Standard Python imports for I/O (`io`, `json`, `base64`, `urllib.request`, `subprocess`, `pathlib`).
- Configuration pulled from a shared `config.py` module (endpoints, paths, credentials).

Other tools in the registry include `stage_netboot.py` (stages hands-free PXE netboot profiles for x86_64 Ubuntu 24.04.5 and arm64 Alpine 3.24.4) and hardware discovery tools like `hardware_inventory` and `discover_nodes`, which serve as the sole source of truth for live hardware specs.

---

## 3. How It Is Deployed & Wired Together

### Network & Endpoints

| Service | Node | Port / Endpoint | Protocol |
|:---|:---|:---|:---|
| Fast inference (GGUF) | `maynard` | `:8080` | HTTP (LAN / Tailscale) |
| Vision model (Qwen2.5-VL-7B) | `agx-orin` | `VISION_URL` (from `config.py`) | HTTP JSON |
| PXE staging | PXE server | `PXE_HTTP_PORT` (from `config.py`) | HTTP |

All traffic stays on the LAN or is tunneled via **Tailscale HTTPS**—no external API calls are made for inference, vision, or transcription.

### Infrastructure as Code

All worker services are provisioned declaratively via **Ansible playbooks** stored in `~/homelab-iac`. The `profile_infra.yaml` file defines each node's registered state, endpoint addresses, hardware specs, and roles. For `maynard`, the profile records:

- **Architecture:** `x86_64`
- **CPU:** Intel Core i7-6700K @ 4.00GHz
- **Accelerator:** NVIDIA GeForce GTX 1080 Ti
- **Loaded models:** `:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

Playbooks are written to be **hardware-agnostic**, using Ansible `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without edits.

### Data Flow Summary

```
User Query
    │
    ▼
ai-master (Control Plane)
    │
    ├── Simple query ──► maynard:8080 (GTX 1080 Ti, fast tokens)
    │
    ├── Complex reasoning ──► agx-orin (32B model)
    │
    └── Image/vision task ──► vision_analyze.py
                                │
                                ├─ Reads image → base64 encode
                                ├─ POST JSON → VISION_URL (agx-orin)
                                └─ Returns text analysis
```

The `ai-master` node acts as the **control plane**—it manages tool registries and state but never stores heavy model weights or vector databases. Inference work is delegated to the appropriate worker node based on task complexity, and all results flow back through the control plane to the user.

### Key Design Principles

1. **Local-first privacy:** Voice transcription, DSP speech synthesis, semantic RAG search, and LLM inference all run 100% locally.
2. **Reproducible IaC:** All worker services are provisioned via Ansible and inspected/committed to Git before execution.
3. **Right-sized inference:** Speed vs. depth is matched to task requirements—no single node tries to do everything.
4. **Hardware-agnostic playbooks:** Capability checks and fact-based configuration ensure playbooks survive hardware changes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:52 PM EST.*
