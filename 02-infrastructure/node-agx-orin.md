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

A future **vision-model** service is planned (on-demand, port/unit TBD via inventory variables).

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a **quantized** (IQ4_XS) variant of the Qwen4-35B-A3B model, split across two GGUF shards. The model path on disk is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full frequency.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

A dedicated systemd unit (`jetson-clocks.service`) ensures clocks are re-locked on every boot.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS configuration |
| `tune-agx-architect.yml` | LLM inference tuning |

#### `setup-agx-orin.yml` — Baseline Setup

This playbook performs initial provisioning:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** configured on `eno1` with DHCP (connection name: "Wired connection 1") for Pi-hole DNS and DHCP reservation
- **Package installs:** `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH and lib64 to `LD_LIBRARY_PATH`)
- **Power mode** set to MAXN (`nvpmodel -m 0`)
- **`jetson-clocks.service`** created and enabled for persistent clock locking
- **Docker** started and enabled

#### `tune-agx-architect.yml` — Architect Role Tuning

This playbook configures `llama-server` for the tier-2 deep strategist role:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

Key tasks:

1. **Ensure MAXN power mode** — runs `nvpmodel -m 0` and `jetson_clocks` (idempotent, no-change guard)
2. **Deploy systemd unit** — writes `/etc/systemd/system/llama-server.service` with description "llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)", ordered `After=network.target`

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Drift & Reachability

The node is currently **unregistered** (`registered: false`) and **unreachable** at discovery time. All detected roles and services are empty in the latest snapshot. The defined intent (three services, two roles) remains the authoritative configuration. Once the node comes back online, discovery should reconcile detected state against defined state and clear drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line designation for high-performance Jetson embedded modules |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and GPU programming model |
| **Docker** | Container runtime that packages applications into isolated, portable containers |
| **GGUF** | File format for storing quantized large language models, used by llama.cpp |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that reduces model size at the cost of minor precision loss |
| **LLM** | Large Language Model — a neural network trained on text for generation and reasoning tasks |
| **MAXN** | Maximum Power Now — the highest Jetson power mode, unlocking all cores at full clock speed |
| **nvpmodel** | NVIDIA command-line tool to set the Jetson power/thermal profile |
| **Pi-hole** | Network-level ad blocker that acts as a DNS server; the node uses DHCP reservation for consistent addressing |
| **Qdrant** | Open-source vector similarity search engine used for RAG retrieval |
| **RAG** | Retrie

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:27 PM EST.*
