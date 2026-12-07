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

The homelab uses a **right-sized inference** approach documented in the IaC README:

| Tier | Node | Use Case |
|:---|:---|:---|
| **Fast / Everyday** | `maynard` (GTX 1080 Ti, discrete VRAM) | High token-rate queries, tool loops, routine completions |
| **Deep / Complex** | `agx-orin` (32B-class model) | Multi-file code surgery, complex planning, vision-language tasks |

Everyday queries and tool loops execute at high token rates on dedicated discrete VRAM (`z170n`), while complex planning and multi-file code surgery escalate to a 32B reasoning model (`agx-orin`). This keeps latency low for routine work while reserving the AGX Orin's larger context and multimodal capabilities for tasks that genuinely need them.

### Lab-Runner Tool Registry

The `lab-runner` on `ai-master` hosts a collection of Python-based tool plugins that the LLM agent can invoke. Each tool follows a consistent pattern:

- A `TOOL_NAME` constant (e.g., `"vision_analyze"`, `"stage_netboot"`)
- A `TOOL_DESC` string describing arguments and purpose
- Standard Python imports for I/O (`pathlib`, `io`, `json`, `urllib.request`, `subprocess`)

These tools are **not** heavy services themselves—they are lightweight orchestrators that call out to inference endpoints, PXE servers, or other infrastructure. The `ai-master` node is explicitly designated as the **control plane**, handling tool registries and state management but never heavy model weights or vector databases.

---

## 3. How It Is Deployed & Wired Together

### Network Topology & Ports

| Service | Endpoint | Port | Protocol |
|:---|:---|:---|:---|
| Fast inference (maynard) | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` | **8080** | HTTP (llama.cpp API) |
| Vision model (agx-orin) | Configured via `VISION_URL` in `config.py` | — | HTTPS via Tailscale |
| PXE staging server | `PXE_HOST` / `PXE_HTTP_PORT` | — | HTTP |

All inter-node communication stays on the LAN or over **Tailscale HTTPS**, ensuring no traffic leaves the private network.

### Deployment via Ansible

All worker services are provisioned declaratively via **Ansible playbooks** stored in `~/homelab-iac`. The `profile_infra.yaml` file defines each node's registered status, endpoint address, SSH port, FQDN, hardware specs (CPU, memory, accelerator, OS, init system, Docker availability), and roles. Playbooks are written to be **hardware-agnostic**, using:

- `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`)
- Filesystem UUIDs/labels (`UUID=...`)
- Capability checks (`command -v nvidia-smi`)

This ensures playbooks survive hardware upgrades, drive swaps, and node migrations without edits.

### Data Flow: Vision Analysis End-to-End

```
Agent (ai-master)
  → calls vision_analyze(image_path, question)
    → reads image from local disk
    → base64-encodes it
    → POSTs JSON to VISION_URL (agx-orin, Qwen2.5-VL-7B)
    ← receives textual analysis
  ← returns result to agent context
```

### Data Flow: Fast Inference

```
Agent (ai-master)
  → routes routine query to maynard:8080
    → llama.cpp serves Qwen4-35B-A3B-UD-IQ4_XS GGUF
    ← streams tokens back
  ← result returned to agent
```

### Infrastructure as Code Discipline

The `homelab-iac` repository is inspected and committed to Git **before** execution, providing full auditability. The `lab-runner` itself lives on `ai-master` and handles orchestration—tool registries, state management, and agent coordination—while never storing model weights locally. Model files (GGUF shards, vision model weights) reside on their respective inference nodes (`maynard`, `agx-orin`) and are loaded at service start time.

---

## Summary

The edge inference stack is a clean separation of concerns: `ai-master` orchestrates, `maynard` handles speed, and `agx-orin` handles depth and vision. All communication is local-first, all provisioning is declarative via Ansible, and all tool plugins follow a uniform Python interface that the LLM agent can discover and invoke autonomously.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:59 AM EST.*
