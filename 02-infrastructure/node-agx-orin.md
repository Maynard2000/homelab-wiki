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

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter Mixture-of-Experts model (Qwen4-35B-A3B) quantized to IQ4_XS format, split across two GGUF shards. The model file resides at `/opt/models/UD-IQ4_XS/` on the node.

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking.

A dedicated `jetson-clocks.service` systemd unit ensures clocks are re-locked on every boot.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS configuration |
| `tune-agx-architect.yml` | LLM inference tuning |

#### Baseline Setup (`setup-agx-orin.yml`)

This playbook performs first-boot provisioning:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** configured on interface `eno1` (connection name: "Wired connection 1") with DHCP, reserved via Pi-hole
- **Package installs:** curl, git, htop, tmux, cmake, build-essential, python3-venv
- **CUDA environment:** `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
- **Power mode:** `nvpmodel -m 0` (MAXN)
- **Clock lock service:** `jetson-clocks.service` (oneshot, runs `jetson_clocks` after `multi-user.target`)
- **Docker:** started and enabled

#### Architect Tuning (`tune-agx-architect.yml`)

This playbook configures `llama-server` for the deep-strategist role:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080` (all interfaces)
- **Context size:** 65,536 tokens
- **Service user:** `maynard`
- **Systemd unit** deployed to `/etc/systemd/system/llama-server.service`

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` to guarantee maximum clocks before inference begins.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `qdrant.service` | standard | enabled at boot |
| `raphael-rag.service` | standard | enabled at boot |
| `llama-server.service` | standard | enabled at boot |
| `jetson-clocks.service` | oneshot | after multi-user.target |

### Connectivity Notes

The node is currently **unreachable** during discovery scans. The `registered: false` flag in `profile_infra.yaml` indicates it is not yet formally enrolled in the IaC inventory. Once powered on and connected, it should respond on port 8080 for inference requests and port 8002 for RAG queries. The tier-1 node (`maynard-Z170N-Gaming-5`) routes deep-reasoning requests to this endpoint.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson modules (Advanced GPU eXperience) |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **Docker** | Container platform that packages applications with dependencies into portable images |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp for storing quantized model weights |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that reduces model size while preserving quality |
| **LLM** | Large Language Model — a neural network trained on text, capable of generation and reasoning |
| **MAXN** | Maximum Performance power mode on Jetson devices (mode 0 in nvpmodel) |
| **MoE** | Mixture-of-Experts — an architecture where only a subset of model parameters activate per token, reducing compute |
| **nvgpu** | NVIDIA GPU kernel driver

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:43 AM EST.*
