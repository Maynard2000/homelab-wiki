# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

### Services

Three systemd-managed services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

A future **vision-model** service is planned (on-demand state) but not yet deployed.

### LLM Inference (llama-server)

The `llama-server` binary lives at `/opt/llama.cpp/build/bin/llama-server` and serves the **Qwen4-35B-A3B-UD-IQ4_XS** model. The model is split into two GGUF shards; the primary shard is loaded from:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

Key runtime parameters (from `tune-agx-architect.yml`):

- **Bind:** `0.0.0.0:8080` (all interfaces)
- **[Context size](/glossary#context-size):** 65,536 tokens
- **Service user:** `maynard`
- **Power mode:** MAXN (mode 0) with locked clocks via `jetson_clocks`

The [systemd](/glossary#systemd) unit description reads: *"llama.cpp CUDA Inference Server ([AGX Orin](/glossary#agx-orin) Qwen4-35B Architect)"*, confirming this node's architect-tier role.

### RAG Stack

- **Qdrant** (port `6333`) — vector database for semantic search
- **raphael-rag** (port `8002`) — API layer that queries Qdrant and feeds context to the LLM

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

1. Passwordless sudo for user `maynard`
2. Ethernet (`eno1`) configured via NetworkManager for DHCP reservation
3. Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
4. CUDA environment variables set in `/etc/profile.d/cuda.sh`
5. Power mode locked to MAXN (`nvpmodel -m 0`)
6. `jetson-clocks.service` created to lock CPU/GPU clocks at boot
7. [Docker](/glossary#docker) enabled and started

---

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM API) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector DB) | HTTP/gRPC |

### Systemd Units

| Unit file | Purpose |
|---|---|
| `llama-server.service` | CUDA inference server, Qwen4-35B |
| `raphael-rag.service` | RAG retrieval API |
| `qdrant.service` | Vector database engine |
| `jetson-clocks.service` | Lock clocks to max on boot |

### Ansible Playbooks

| Playbook | Role |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, packages, CUDA, power) |
| `tune-agx-architect.yml` | Deploy/update llama-server unit for architect role |

The `tune-agx-architect.yml` playbook handles both power tuning (`nvpmodel -m 0`, `jetson_clocks`) and systemd unit deployment, making it the go-to for model or parameter changes.

### Drift Monitoring

`profile_infra.yaml` tracks defined vs. detected state. Currently all three services match — no drift. The loaded model is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC/module for edge AI and robotics workloads |
| **aarch64** | 64-bit ARM architecture; the CPU instruction set used by the Jetson |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents to an LLM before inference |
| **Qdrant** | Open-source vector database optimized for semantic similarity search |
| **GGUF** | File format for llama.cpp models; stores quantized weights in a single (or sharded) file |
| **UD-IQ4_XS** | Quantization scheme — ultra-dense 4-bit with extra-small group size; balances quality vs. memory |
| **CUDA** | NVIDIA's parallel computing platform and GPU programming model |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface on Jetson platforms |
| **MAXN** | Maximum Performance power mode on Jetson (mode 0); unlocks all CPU/GPU cores at full clock |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to maximum for consistent performance |
| **nvpmodel** | NVIDIA tool to switch Jetson power modes (performance vs. power-saving) |
| **systemd** | Init system and service manager on Linux; manages unit files for daemons |
| **Docker** | Container runtime for packaging applications in isolated environments |
| **Drift** | Mismatch between defined (desired) state and detected (actual) state in IaC |
| **Tier-2 deep strategist** | Role label for the node handling complex, high-context reasoning tasks |
| **Edge AI worker**

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:34 AM EST.*
