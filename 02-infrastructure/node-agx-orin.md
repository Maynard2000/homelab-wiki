# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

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

The **llama-server** instance is loaded with `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` — the first shard of a two-part quantized model. It binds to `0.0.0.0:8080` and serves as the primary inference endpoint for deep reasoning requests.

**Qdrant** provides the vector database backend on port 6333, and **raphael-rag** exposes the retrieval-augmented generation API on port 8002, querying Qdrant and feeding context to the [LLM](/06-learning/how-rag-works).

### Model Configuration

The `tune-agx-architect.yml` playbook defines the llama-server deployment parameters:

| Parameter | Value |
|---|---|
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind address | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0) with locked CPU/GPU clocks via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`, ensuring maximum performance from first boot.
2. **Playbook enforcement** — `tune-agx-architect.yml` re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying the llama-server unit, guaranteeing clocks are locked even after manual intervention.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** configured on `eno1` with DHCP (connection name: "Wired connection 1") for Pi-hole DNS reservation
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH and `/usr/local/cuda/lib64` to LD_LIBRARY_PATH)
- **Baseline packages**: curl, git, htop, tmux, cmake, build-essential, python3-venv
- **[Docker](/glossary#docker)** started and enabled

---

## Deployment & Wiring

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference (OpenAI-compatible API) |
| 8002 | raphael-rag | RAG retrieval API |
| 6333 | qdrant | Vector database |

### Systemd Units

All three services run as systemd units under the `maynard` user account. The llama-server unit is deployed by `tune-agx-architect.yml` to `/etc/systemd/system/llama-server.service` with `After=network.target` dependency. The `jetson-clocks.service` is a oneshot unit with `RemainAfterExit=yes` and `WantedBy=multi-user.target`.

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, packages, CUDA, power) |
| `tune-agx-architect.yml` | Deploy llama-server for Architect role with MAXN clocks |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation). The tune playbook copies the systemd unit file directly with `mode: "0644"` and sets the model path, context size, and bind address as variables.

### Drift Detection

`profile_infra.yaml` compares **defined** (operator intent) against **detected** (machine-observed) state. All three services match — no drift. The future `vision-model` service is excluded from drift calculations per the `state_semantics` rules.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ARM64 / aarch64** | A processor architecture using 64-bit RISC instructions, common in embedded and mobile devices — unlike x86_64 used in desktops/servers. |
| **CUDA** | NVIDIA's parallel computing platform and API that lets software leverage GPU hardware for general-purpose processing (not just graphics). |
| **Docker** | A platform for running applications in lightweight containers — isolated processes that share the host kernel but have their own filesystem and network. |
| **GGUF** | A file format for storing large language models optimized for use with llama.cpp; supports quantization and metadata in a single file. |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math, repurposed for AI inference workloads. |
| **LD_LIBRARY_PATH** | An environment variable telling the Linux dynamic linker where to find shared libraries (.so files) at runtime. |
| **LLM** | Large Language Model — a neural network trained on text that can generate, reason about, and summarize language. |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface, exposed

---
*Curated by Raphael from Git + RAG on 2026-12-21 05:35 PM EST.*
