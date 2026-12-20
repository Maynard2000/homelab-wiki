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
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split into two GGUF shards. The model file resides at:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

Key inference parameters (from the tuning playbook):

| Parameter | Value |
|---|---|
| Context size | 65,536 tokens |
| Bind address | `0.0.0.0` |
| Bind port | 8080 |
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Service user | `maynard` |

### Power & Clock Configuration

The node runs at **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` systemd unit (Type=oneshot, `RemainAfterExit=yes`), and re-applied during tuning playbooks.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node configuration:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** configuration on interface `eno1` (connection name "Wired connection 1") with DHCP, reserved via Pi-hole
- **Package installation**: curl, git, htop, tmux, cmake, build-essential, python3-venv
- **CUDA environment**: sets `PATH` and `LD_LIBRARY_PATH` in `/etc/profile.d/cuda.sh`
- **Power mode**: applies `nvpmodel -m 0` and creates `jetson-clocks.service`
- **Docker**: ensures the Docker daemon is started and enabled

**2. `tune-agx-architect.yml` — Inference Tuning**

This playbook configures `llama-server` for the Architect role:

- Re-applies MAXN power mode and locked clocks
- Deploys the `llama-server.service` systemd unit with the full model path, context size, and bind configuration

### Network Ports

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector DB API |
| 8002 | raphael-rag | RAG knowledge API |
| 8080 | llama-server | LLM inference (OpenAI-compat) |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `jetson-clocks.service` | oneshot | Lock clocks at boot |
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector database |
| `raphael-rag.service` | long-running | RAG API backend |

### Drift & Recovery

The node is currently **unreachable** at discovery time (`detected: []` for roles and services, `status.detected: unreachable`). When the node comes back online, discovery should re-populate detected roles and service states. The `tune-agx-architect.yml` playbook can be re-run to ensure the inference configuration is current.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ARM64 / aarch64** | A 64-bit processor architecture used in mobile devices, embedded systems, and servers like the Jetson. Different from x86_64 (Intel/AMD desktop). |
| **CUDA** | NVIDIA's parallel computing platform and API. Allows GPU-accelerated general-purpose computation, essential for running ML inference on NVIDIA hardware. |
| **GGUF** | A binary file format for storing model weights used by llama.cpp. "Split shards" means a large model is divided into multiple files that load together. |
| **UD-IQ4_XS** | An ultra-dense 4-bit quantization scheme. Reduces model size (and memory usage) at the cost of minor precision loss, enabling larger models to fit in limited VRAM/RAM. |
| **nvpmodel** | NVIDIA's power management tool on Jetson devices. Mode 0 = MAXN (maximum performance); other modes trade performance for power savings. |
| **jetson_clocks** | A Jetson utility that pins CPU, GPU, and EMC (memory controller) frequencies to their maximum, eliminating dynamic frequency scaling. |
| **RAG** | Retrieval-Augmented Generation. A technique where an LLM's response is grounded in documents retrieved from a vector database, reducing hallucination. |
| **Qdrant** | An open-source vector database optimized for similarity search. Stores embeddings produced by embedding models for fast nearest-neighbor lookups. |
| **llama-server** | The HTTP server component of llama.cpp that exposes an OpenAI-compatible API for running GGUF models on local

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:18 PM EST.*
