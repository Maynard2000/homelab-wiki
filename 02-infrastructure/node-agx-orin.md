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
| llama-server | 8080 | `llama-server.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| qdrant | 6333 | `qdrant.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to 4-bit using the UD-IQ4_XS scheme. The model is split across two GGUF shards (`00001-of-00002`), stored at:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binary lives at `/opt/llama.cpp/build/bin/llama-server` and binds to `0.0.0.0:8080` with a **65,536-token context window**, enabling deep multi-step reasoning across long documents.

### Power & Performance Tuning

The node runs at maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU, GPU, and memory frequencies to their maximum values, preventing dynamic downclocking.

A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node configuration:

- **Passwordless sudo** for the `maynard` user via `/etc/sudoers.d/maynard`
- **Ethernet configuration** on interface `eno1` (connection name "Wired connection 1") set to DHCP via NetworkManager (`nmcli`), with a Pi-hole DHCP reservation for stable addressing
- **System updates** — apt cache refresh and safe upgrades
- **Package installs** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- **CUDA environment** — `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
- **Power mode** — sets MAXN via `nvpmodel -m 0`
- **Clock locking** — deploys and enables `jetson-clocks.service`
- **Docker** — ensures Docker daemon is started and enabled

**2. `tune-agx-architect.yml` — Architect Role Tuning**

This playbook configures `llama-server` specifically for the tier-2 deep strategist role:

- Applies MAXN power mode and `jetson_clocks` at runtime
- Deploys a custom systemd unit for `llama-server` with the Architect model path, 65536 context size, and `0.0.0.0:8080` binding

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector DB) | HTTP |

### Systemd Units

| Unit | Purpose |
|---|---|
| `llama-server.service` | CUDA inference server (Qwen4-35B Architect) |
| `raphael-rag.service` | RAG knowledge-retrieval API |
| `qdrant.service` | Vector database engine |
| `jetson-clocks.service` | Oneshot: locks clocks at max on boot |

### Drift & Remediation

The node currently reports `drift: present` with `detected: unreachable`. When the node comes back online, discovery should confirm all three services running and the Qwen4-35B model loaded on port 8080. If drift persists, re-run `setup-agx-orin.yml` followed by `tune-agx-architect.yml` to reconcile defined intent with live state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC (System on Chip) for edge AI and robotics workloads |
| **aarch64** | 64-bit ARM processor architecture, used in Jetson boards, phones, and servers |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **GGUF** | A file format for storing quantized large language models, optimized for llama.cpp |
| **UD-IQ4_XS** | An ultra-dense 4-bit quantization scheme that compresses model weights while preserving quality |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents to an LLM before generating answers |
| **Qdrant** | An open-source vector database used to store and search document embeddings for RAG |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface on Jetson platforms |
| **nvpmodel** | NVIDIA command-line tool to set power/performance modes on Jetson devices |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum for consistent peak performance |
| **MAXN** | Jetson's maximum-performance power mode (mode 0), enabling all available

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:44 PM EST.*
