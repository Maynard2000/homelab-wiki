# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag [API](/glossary#api) — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: none` — all defined services are detected as running and match intent.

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
| Detected (live) | tier-2-deep-strategist, edge-ai-worker |
| Future (planned) | vision-inference, ml-offload |

---

## Configuration & Components

### Running Services

Three systemd-managed services run on `agx-orin`, all confirmed active with zero drift:

| Service | Port | Unit | Model / Role |
|---|---|---|---|
| llama-server | 8080 | llama-server.service | Qwen4-35B-A3B (UD-IQ4_XS) |
| raphael-rag | 8002 | raphael-rag.service | RAG API backend |
| qdrant | 6333 | qdrant.service | Vector store |

### LLM Inference Stack

The `llama-server` service runs the **Qwen4-35B-A3B** model using the `UD-IQ4_XS` quantization scheme. The model is split into two GGUF shards (`00001-of-00002`), with the primary shard loaded from:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The binary lives at `/opt/llama.cpp/build/bin/llama-server` and binds to `0.0.0.0:8080` with a **65,536-token context window** — a large context that enables deep multi-step reasoning chains. The service runs under the `maynard` user account.

### Power & Clock Configuration

The Jetson is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum frequencies.

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clock locking persists across reboots, triggered after `multi-user.target`.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- **Passwordless sudo** for the `maynard` user via `/etc/sudoers.d/maynard`
- **Ethernet** configured on `eno1` with DHCP (connection name: "Wired connection 1") for Pi-hole DNS reservation
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH and `/usr/local/cuda/lib64` to LD_LIBRARY_PATH)
- **Baseline packages**: curl, git, htop, tmux, cmake, build-essential, python3-venv
- **[Docker](/glossary#docker)** service started and enabled

---

## Deployment & Wiring

### Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Full baseline provisioning |
| `tune-agx-architect.yml` | LLM tuning + systemd deploy |

The **tune playbook** (`tune-agx-architect.yml`) is the key deployment artifact for the inference role. It:

1. Applies [MAXN](/glossary#maxn) power mode and locks clocks at runtime
2. Deploys the `llama-server.service` systemd unit to `/etc/systemd/system/` with the Architect-role configuration (CUDA inference, Qwen4-35B model path, 65K context, bind on `0.0.0.0:8080`)

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM API) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector DB) | HTTP/gRPC |

### Systemd Units

All three services are **enabled** (start on boot) and **running**. The `llama-server.service` unit is deployed by Ansible with `After=network.target` ordering. The `jetson-clocks.service` is a oneshot that runs at boot to lock hardware clocks before the inference server starts.

### Drift Monitoring

The `profile_infra.yaml` IaC file tracks defined vs. detected state. Currently:

- **Defined services**: 3 (qdrant, raphael-rag, [llama-server](/glossary#llama-server))
- **Detected services**: 3 (all running, all ports matched)
- **Drift**: `none`
- **Loaded model**: `:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

A future `vision-model` service is declared in the profile with `state: on-demand` but is not yet deployed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **GGUF** | A file format for storing quantized LLM weights, used by llama.cpp. Models can be split into multiple shards. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface on Jetson platforms. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant context before generating a response. |
| **Qdrant** | An open-source vector database used for storing and querying embeddings in the RAG pipeline. |
| **UD-IQ4_XS** | An ultra-dense 4-bit quantization scheme that reduces model size while preserving quality, enabling large models on constrained hardware. |
| **MAXN** | Maximum Performance power mode on Jetson devices (mode 0), unlocking all available CPU/GPU clock speeds. |
| **nvpmodel** | NVIDIA's command-line tool for switching power modes on Jetson platforms. |
| **jetson_clocks** | A Jetson utility that locks CPU, GPU, and EMC clocks to maximum frequency for

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:09 AM EST.*
