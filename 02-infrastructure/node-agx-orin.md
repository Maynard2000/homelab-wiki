# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — **Qdrant** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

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

---

## Configuration & Components

### Services

Three systemd services are defined and enabled on `agx-orin`:

| Service | Port | Unit File | Purpose |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API backend |
| qdrant | 6333 | `qdrant.service` | Vector database |

A future **vision-model** service is planned (on-demand, port/unit TBD via inventory variables).

### Inference Model

The `llama-server` runs **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format. The model is split across two GGUF shards:

- `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf`

Model path on disk: `/opt/models/UD-IQ4_XS/`. The server binds to `0.0.0.0:8080` with a **65,536-token context window** for deep multi-step reasoning.

### Power & Performance Tuning

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and `jetson_clocks` to pin CPU/GPU clocks at maximum. A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) re-applies clock locks on every boot.

### Baseline Setup

The `setup-agx-orin.yml` playbook configures:

- **Passwordless sudo** for user `maynard`
- **Ethernet** (`eno1`, "Wired connection 1") set to DHCP for Pi-hole reservation
- **CUDA environment** via `/etc/profile.d/cuda.sh` (PATH + LD_LIBRARY_PATH)
- **Docker** started and enabled
- **Baseline packages**: curl, git, htop, tmux, cmake, build-essential, python3-venv

---

## Deployment & Wiring

### Playbooks

| Playbook | Role |
|---|---|
| `setup-agx-orin.yml` | Baseline OS, network, CUDA, Docker |
| `tune-agx-architect.yml` | Power locks + llama-server unit |

### systemd Unit: llama-server

Deployed by `tune-agx-architect.yml` to `/etc/systemd/system/llama-server.service`:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target

[Service]
ExecStart=/opt/llama.cpp/build/bin/llama-server \
  --model /opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf \
  --host 0.0.0.0 --port 8080 --ctx-size 65536
```

Key variables from the playbook:

| Variable | Value |
|---|---|
| `service_user` | maynard |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP/gRPC |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

### Drift & Reachability

`profile_infra.yaml` shows `registered: false` and `detected: unreachable`. When the node comes back online, discovery will repopulate the `detected` roles and services. The RAG hits confirm that when reachable, all three services (qdrant, raphael-rag, llama-server) are observed **running** with the correct model loaded — indicating the defined state is accurate and drift is transient (likely a power-off or network issue).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's "Automated GPU eXperience" line — embedded AI computing platforms |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated computation |
| **GGUF** | A binary file format for storing llama.cpp models (quantized weights + metadata) |
| **GPU** | Graphics Processing Unit — massively parallel processor used for AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module on Linux |
| **Pi-hole** | Network-level ad blocker that also acts as a DHCP server |
| **Qdrant** | An open-source vector similarity search engine (database) |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved knowledge |
| **SoC** | System on a Chip — all computing components integrated onto one chip |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit Extra Small) reducing model size |
| **nvpmodel** | NVIDIA command-line tool to set power/clock modes on Jetson devices |
| **jetson_clocks** | NVIDIA utility that pins all CPU/GPU/EMC clocks to their maximum values |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **oneshot** | A systemd service

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:16 AM EST.*
