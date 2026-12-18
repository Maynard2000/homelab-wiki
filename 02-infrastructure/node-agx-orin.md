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
| llama-server | 8080 | llama-server.service | enabled |
| raphael-rag | 8002 | raphael-rag.service | enabled |
| qdrant | 6333 | qdrant.service | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split across two GGUF shards (`-00001-of-00002.gguf`). The model path on disk is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binds to `0.0.0.0:8080` with a **65,536-token context window**, making it suitable for long-context reasoning tasks that the tier-1 node's smaller model cannot handle.

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`, ensuring maximum performance from boot.
2. **Ansible playbook** (`tune-agx-architect.yml`) — re-applies `nvpmodel -m 0` and `jetson_clocks` during tuning runs, guaranteeing the node stays at peak clocks even after manual intervention.

### CUDA Environment

CUDA paths are configured system-wide via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

This ensures all users and services can locate CUDA binaries and shared libraries without per-user configuration.

---

## Deployment & Wiring

### Network Configuration

The node's Ethernet interface (`eno1`) is managed via NetworkManager under the connection profile **"Wired connection 1"**, configured for DHCP (automatic IP). A Pi-hole DHCP reservation ensures a stable address. The Ansible playbook reloads the connection after any network config change.

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The initial provisioning playbook performs these steps in order:

| Step | Action |
|---|---|
| 1 | Passwordless sudo for user `maynard` |
| 2 | Ethernet DHCP config via `nmcli` |
| 3 | `apt update` + safe upgrades |
| 4 | Install CLI/build tools (curl, git, cmake, etc.) |
| 5 | CUDA environment in `/etc/profile.d/` |
| 6 | Set MAXN power mode (`nvpmodel -m 0`) |
| 7 | Deploy `jetson-clocks.service` for boot |
| 8 | Ensure Docker is started and enabled |

### Architect Tuning Playbook (`tune-agx-architect.yml`)

This playbook reconfigures `llama-server` for the Architect role:

- **Service user:** `maynard`
- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model:** Qwen4-35B-A3B-UD-IQ4_XS (shard 1 of 2)
- **Bind:** `0.0.0.0:8080`
- **Context size:** 65,536 tokens
- **Systemd unit:** deployed to `/etc/systemd/system/llama-server.service`

The unit description reads: *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"* with `After=network.target` ordering.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference API |
| 8002 | raphael-rag | RAG knowledge API |
| 6333 | qdrant | Vector database |

### Drift & Recovery

Since the node is currently **unreachable**, all detected states are empty. Once connectivity is restored, running the tuning playbook will reconcile the live state with defined intent. The `profile_infra.yaml` drift flag will clear on the next successful discovery cycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance ARM-based system-on-chip designed for edge AI and robotics workloads |
| **aarch64** | The 64-bit ARM processor architecture (also called ARM64) |
| **SoC** | System on a Chip — all core computing components integrated onto a single circuit |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface for Jetson devices |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents to an LLM to improve accuracy |
| **GGUF** | A model file format optimized for llama.cpp inference, supporting quantization and memory-mapping |
| **UD-IQ4_XS** | An ultra-dense 4-bit quantization scheme that compresses model weights while preserving quality |
| **Qwen4-35B-A3B** | A 35-billion-parameter language model from Alibaba's Qwen series, using a Mixture-of-Experts architecture (A3B = 3B active parameters) |
| **Context window** | The maximum number of tokens (word

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:49 AM EST.*
