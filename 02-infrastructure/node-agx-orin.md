# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time, so detected roles and services are empty. The defined intent remains authoritative.

---

## Configuration & Components

### Services

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | LLM inference (Qwen4-35B) |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API backend |
| qdrant | 6333 | `qdrant.service` | Vector database store |

A future **vision-model** service is planned (on-demand, port TBD).

### Loaded Model

The node runs **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** on port 8080. This is a quantized GGUF model split across two shards, served via llama.cpp's CUDA-accelerated inference server.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **nvpmodel -m 0** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at maximum frequency)
- **jetson_clocks** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking during inference

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clocks are re-locked on every boot.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via NetworkManager for Pi-hole DHCP reservation
- CUDA environment variables exported in `/etc/profile.d/cuda.sh`
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Docker service enabled and started

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (REST API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | enabled at boot |
| `raphael-rag.service` | long-running | enabled at boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

The `llama-server.service` unit is deployed by `tune-agx-architect.yml` and binds to `0.0.0.0:8080` with a context size of **65 536 tokens**. The binary lives at `/opt/llama.cpp/build/bin/llama-server` and the model path is `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | Deploy llama-server unit, lock clocks |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation). The service user is `maynard`.

### Connectivity Notes

The node is currently **unreachable** at discovery time (`status.detected: unreachable`). SSH access is configured via the inventory endpoint (address, ssh_port, fqdn resolved from `inventory.json`). The node is not yet registered (`registered: false`) in the IaC profile, meaning automated discovery has not confirmed its presence on the network.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before answering, grounding its responses in real data |
| **GGUF** | A binary file format for storing quantized language models, used by llama.cpp |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **SoC** | System on a Chip — all core computing components integrated onto a single circuit board |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface on Jetson/embedded platforms |
| **MAXN** | Maximum Power mode on Jetson — unlocks all CPU/GPU cores at peak frequency |
| **nvpmodel** | NVIDIA command-line tool to switch between Jetson power modes |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum, disabling dynamic scaling |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks) |
| **Drift** | The difference between defined intent (what should be running) and detected reality (what is actually running) |
| **Tier-1 / Tier-2** | Homelab inference hierarchy — tier-1 is fast/low-latency (small model), tier-2 is deep/reasoning-heavy (large model) |
| **Qdrant** | An open-source vector similarity search engine used as the RAG knowledge store |
| **aarch64** | The 64-bit ARM architecture, used by the Jetson AGX Orin |
| **IQ4_XS** | A quantization scheme (4-bit extra-small) that reduces model size at the cost of minor accuracy loss |
| **Context size** | The maximum number of tokens (words/subwords) the

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:09 PM EST.*
