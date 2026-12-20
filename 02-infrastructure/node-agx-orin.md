# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — Qdrant vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | qdrant.service | enabled |
| raphael-rag | 8002 | raphael-rag.service | enabled |
| llama-server | 8080 | llama-server.service | enabled |

A future **vision-model** service is planned (on-demand state), with port and unit details to be filled in from inventory.

### Inference Model

The `llama-server` service loads the **Qwen4-35B-A3B-UD-IQ4_XS** model, stored as a two-shard GGUF file at `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. The server binds to `0.0.0.0:8080` with a context window of **65,536 tokens**, making it suitable for long-context reasoning tasks that the tier-1 node's smaller model cannot handle.

### Power & Performance Tuning

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated `jetson-clocks.service` systemd unit ensures clocks are re-applied on every boot. This guarantees consistent inference throughput without thermal throttling.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node configuration:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** configured on `eno1` with DHCP (connection name: "Wired connection 1") for Pi-hole DNS reservation
- **Package installs:** curl, git, htop, tmux, cmake, build-essential, python3-venv
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (PATH + LD_LIBRARY_PATH)
- **Power mode** set to MAXN (`nvpmodel -m 0`)
- **jetson-clocks.service** created and enabled to lock CPU/GPU clocks at boot
- **Docker** started and enabled

**2. `tune-agx-architect.yml` — Inference Role Tuning**

This playbook configures the node specifically for its Architect (tier-2) role:

- Re-applies MAXN power mode and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit with full CUDA inference configuration
- Sets model path, bind address (`0.0.0.0:8080`), and context size (65536)
- Runs as service user `maynard`
- Binary path: `/opt/llama.cpp/build/bin/llama-server`

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

### Systemd Units

| Unit | Purpose |
|---|---|
| qdrant.service | Vector database for RAG |
| raphael-rag.service | RAG retrieval API |
| llama-server.service | CUDA LLM inference server |
| jetson-clocks.service | Boot-time clock lock (oneshot) |

### Drift & Remediation

The node currently shows `drift: present` with `detected: unreachable`. When the node comes back online, discovery should confirm all three services running and the Qwen4-35B model loaded on port 8080. If drift persists, re-run `setup-agx-orin.yml` followed by `tune-agx-architect.yml` to reconcile state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's "Automotive/Gaming eXperience" product line for embedded GPU computing |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **GGUF** | A file format for storing quantized large language models, optimized for llama.cpp inference |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math workloads |
| **LD_LIBRARY_PATH** | An environment variable telling Linux where to find shared libraries at runtime |
| **LLM** | Large Language Model — an AI model trained on massive text corpora to generate and reason about language |
| **MAXN** | NVIDIA Jetson's maximum-performance power mode (mode 0), unlocking all CPU/GPU cores at full clock |
| **nvgpu** | NVIDIA's kernel-level GPU driver for Tegra/Jetson platforms |
| **nvpmodel** | NVIDIA command-line tool to switch Jetson power modes |
| **Pi-hole** | A network-level ad blocker that doubles as a DNS server |
| **Qdrant** | An open-source vector similarity search engine used for RAG retrieval |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents to an LLM to improve factual accuracy |
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit Extra Small) that compresses model weights to reduce memory usage |
| **systemd** | The default init system and service manager on most modern Linux distributions |
| **UD** | Ultra-Dense — a quantization approach that packs more information per bit |

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:00 AM EST.*
