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

1. Reads the image file from disk.
2. Encodes it as **base64** (via Python's `base64` and `io` modules).
3. Sends a JSON request to the **VISION_URL** endpoint (configured in `config.py`), which points to the Qwen2.5-VL-7B model running on `agx-orin`.
4. Returns the model's textual analysis back to the agent.

This means the agent can debug error messages from screenshots, interpret network diagrams, or read handwritten notes—all without any cloud API.

### Tiered Inference Strategy

The homelab uses a **speed-vs-depth routing** model:

- **Fast tier (`maynard` / Z170N):** Dedicated discrete VRAM (GTX 1080 Ti) handles everyday queries and tool loops at high token rates. This is the workhorse for routine interactions.
- **Deep tier (`agx-orin`):** Complex planning tasks, multi-file code surgery, and vision-language work escalate to the 32B reasoning model on the AGX Orin. This node trades raw speed for depth of understanding.

### Supporting Infrastructure

The `homelab-iac` repository provisions all worker services declaratively via **Ansible playbooks**. The AGX Orin's model serving is tracked in `profile_infra.yaml`, which records registered nodes, hardware specs, endpoints, and loaded models. The lab-runner's `SKILLS.md` enforces that hardware specs come from `hardware_inventory` and `discover_nodes` as the sole source of truth—no hardcoded values.

---

## 3. How It's Deployed & Wired Together

### Network & Ports

| Service | Node | Port | Protocol |
|:---|:---|:---|:---|
| LLM Inference (fast) | `maynard` | **8080** | HTTP (llama.cpp server) |
| Vision / Heavy Inference | `agx-orin` | Configured via `VISION_URL` | HTTP over LAN/Tailscale |
| SSH Management | All nodes | Standard SSH | SSH |

All traffic stays on the **LAN** or routes through **Tailscale HTTPS** for remote access. No external API calls are made for inference or vision tasks.

### Configuration Flow

```
lab-runner/
├── config.py              ← Defines VISION_URL, PXE_HOST, SSH credentials
├── tools/
│   ├── vision_analyze.py  ← Vision plugin (calls agx-orin)
│   └── stage_netboot.py   ← PXE provisioning tool
├── SKILLS.md              ← Agent skill definitions & rules
```

The `config.py` module centralizes endpoint URLs. `vision_analyze.py` imports `VISION_URL` from it, making the vision endpoint configurable without touching tool code.

### Infrastructure as Code

All services are provisioned via **Ansible playbooks** in `~/homelab-iac`. Key principles from the codebase:

- **Hardware-agnostic playbooks:** Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades and node migrations without edits.
- **Declarative state:** `profile_infra.yaml` tracks each node's registration status, hardware specs, roles, and loaded models. The `maynard` node entry shows its full hardware profile (i7-6700K, GTX 1080 Ti, x86_64) and its active model on port 8080.
- **Git-first workflow:** Playbooks are inspected and committed to Git before execution, ensuring reproducibility.

### Data Flow Summary

```
User Query → ai-master (lab-runner agent)
                │
                ├─ Routine query → maynard:8080 (fast inference, GTX 1080 Ti)
                │
                ├─ Complex reasoning → agx-orin (32B model)
                │
                └─ Image analysis → agx-orin (Qwen2.5-VL-7B via VISION_URL)
                     └── base64-encoded image + question → JSON response
```

The agent on `ai-master` orchestrates everything, routing each request to the appropriate node based on task complexity. The result is a fully local, privacy-preserving inference stack that scales from quick lookups to deep multi-step reasoning without any cloud dependency.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:41 PM EST.*
