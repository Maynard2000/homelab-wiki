# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves the homelab as the **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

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

A future **vision-model** service is planned (on-demand, port/unit TBD in inventory).

### LLM Inference (llama-server)

The `llama-server` unit runs the llama.cpp CUDA inference server tuned for the Architect role via the `tune-agx-architect.yml` playbook. Key parameters:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080`
- **Context size:** 65,536 tokens
- **Service user:** `maynard`

The playbook also locks the Jetson to **MAXN power mode** (`nvpmodel -m 0`) and applies `jetson_clocks` to pin CPU/GPU frequencies at maximum, ensuring consistent inference throughput.

### RAG Stack

- **Qdrant** (port 6333) — vector database for semantic search over indexed knowledge.
- **raphael-rag** (port 8002) — API layer that orchestrates retrieval and feeds context to the [LLM](/06-learning/how-rag-works).

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

1. Passwordless sudo for user `maynard`
2. Ethernet (`eno1`) configured via NetworkManager for DHCP reservation
3. Safe apt upgrades + baseline packages (curl, git, htop, tmux, cmake, build-essential, python3-venv)
4. CUDA environment variables set in `/etc/profile.d/cuda.sh`
5. MAXN power mode + `jetson-clocks` systemd oneshot service to lock clocks at boot
6. [Docker](/glossary#docker) started and enabled

---

## Deployment & Wiring

### Ports

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference API |
| 8002 | raphael-rag | RAG retrieval API |
| 6333 | qdrant | Vector store |

### Systemd Units

| Unit | Type | Role |
|---|---|---|
| `llama-server.service` | long-running | CUDA inference server |
| `raphael-rag.service` | long-running | RAG API backend |
| `qdrant.service` | long-running | Vector database |
| `jetson-clocks.service` | oneshot | Lock clocks at boot |

### Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, packages, CUDA, power) |
| `tune-agx-architect.yml` | Deploy tuned llama-server unit for tier-2 role |

### Drift Monitoring

`profile_infra.yaml` tracks defined vs. detected state. All three services are defined as `enabled` and detected as `running` with matching ports — drift is `none`. The loaded model is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all core computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and API for GPU-accelerated computing |
| **GGUF** | GPT-Generated Unified Format — file format for storing quantized LLM weights used by llama.cpp |
| **UD-IQ4_XS** | Ultra-Dense 4-bit quantization with extra-small block size — a compression scheme reducing model size while retaining quality |
| **RAG** | Retrieval-Augmented Generation — technique that fetches relevant documents from a knowledge base and injects them into the LLM prompt |
| **API** | Application Programming Interface — a set of endpoints that allow software to communicate over the network |
| **systemd** | Init system and service manager for Linux — handles boot, service lifecycle, and dependencies |
| **Docker** | Container platform — packages applications with their dependencies into portable, isolated containers |
| **nvgpu** | NVIDIA GPU kernel driver — enables Linux to interface with NVIDIA hardware |
| **MAXN** | Maximum Performance power mode on Jetson — unlocks all CPU/GPU cores at highest clock speeds |
| **jetson_clocks** | NVIDIA utility that pins CPU, GPU, and memory frequencies to maximum for consistent performance |
| **nvpmodel** | NVIDIA power model tool — switches between predefined power/performance profiles on Jetson devices |
| **aarch64** | ARM 64-bit architecture — the instruction set used by the Jetson's processor |
| **Drift** | Mismatch between defined intent (what should be running) and detected reality (what is actually running) |
| **Context size** | Maximum number of tokens the model can consider at once — larger context enables longer conversations and documents |
| **Vector store** | Database optimized for storing and searching high-dimensional embeddings (numerical representations of meaning) |
| **nmcli** | NetworkManager command-line interface — tool for configuring network connections on Linux |
|

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:38 AM EST.*
