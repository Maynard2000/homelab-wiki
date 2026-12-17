# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

### Hardware Summary

| Spec | Value |
|---|---|
| Model | NVIDIA Jetson AGX Orin Dev Kit |
| Architecture | aarch64 |
| SoC | NVIDIA Jetson AGX Orin |
| Accelerator | Orin (nvgpu) |
| Init system | systemd |
| Container runtime | Docker |

### Role Assignments

| Category | Roles |
|---|---|
| Active (defined) | tier-2-deep-strategist, edge-ai-worker |
| Detected (live) | *(none — node unreachable)* |
| Future (planned) | vision-inference, ml-offload |

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

---

## Configuration & Components

### Services

Three services are defined and enabled on the node:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port/unit TBD).

### Inference Model

The `llama-server` service loads:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model quantized at IQ4_XS precision, served via llama.cpp with CUDA acceleration. The tune playbook configures it with:

- **Context size:** 65,536 tokens
- **Bind address:** `0.0.0.0:8080`
- **Binary path:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/`
- **Service user:** `maynard`

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full clock.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot unit) and re-applied by the `tune-agx-architect.yml` playbook on each run.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning |
| `tune-agx-architect.yml` | Inference tuning & model config |

**`setup-agx-orin.yml`** performs initial node configuration:

- Configures passwordless sudo for user `maynard`
- Sets up `Wired connection 1` (interface `eno1`) via DHCP for Pi-hole reservation
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment (`/etc/profile.d/cuda.sh`)
- Sets MAXN power mode and creates `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** deploys the inference stack:

- Re-applies `nvpmodel -m 0` and `jetson_clocks`
- Writes the `llama-server.service` systemd unit with full CUDA inference configuration for the Qwen4-35B Architect role

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (`multi-user.target`) |
| `llama-server.service` | long-running | Boot (`network.target`) |
| `qdrant.service` | long-running | Boot |
| `raphael-rag.service` | long-running | Boot |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Network

The node connects via `eno1` using DHCP with a Pi-hole reservation. SSH access uses the standard port defined in inventory. The node is currently **unreachable** at discovery time — all defined services and roles remain the authoritative intent until connectivity is restored.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant context before generating a response, improving factual accuracy. |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp to store quantized model weights. |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that reduces model size and memory usage at the cost of minor precision loss. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single board. |
| **nvgpu** | NVIDIA GPU kernel driver module — the Linux driver exposing the Jetson's GPU to userspace. |
| **MAXN** | Maximum Power Now — the highest Jetson power mode, unlocking all cores at full clock speed. |
| **nvpmodel** | NVIDIA Power Model — CLI tool to switch between Jetson power modes (0 = MAXN). |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum frequency for deterministic performance. |
| **aarch64** | ARM 64-bit architecture — the instruction set used by the Jetson AGX Orin's CPU. |
| **Drift** | Discrepancy between defined intent (what should be running) and detected state (what is actually running). |
| **oneshot** | A systemd unit type for tasks that run once and exit (e.g., clock locking at boot). |
| **DHCP** | Dynamic Host Configuration Protocol — network protocol for automatically assigning IP addresses. |
| **Pi-hole** | Network-level ad blocker that also acts as a DNS server; DHCP reservations ensure consistent IP assignment. |
| **Qdrant** |

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:47 AM EST.*
