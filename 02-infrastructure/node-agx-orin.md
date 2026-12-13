# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG pipeline** (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

No drift exists between defined and detected state — the node matches its intended configuration exactly.

---

## Configuration & Components

### Services

Three services run persistently on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | llama-server.service | running |
| raphael-rag | 8002 | raphael-rag.service | running |
| qdrant | 6333 | qdrant.service | running |

The **llama-server** is the inference engine, currently loaded with `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` — a quantized GGUF model split across two shards. It binds to `0.0.0.0:8080` and serves the OpenAI-compatible API used by downstream tooling.

**raphael-rag** (port 8002) is the custom RAG API layer that sits in front of the vector store, handling retrieval-augmented generation requests. **Qdrant** (port 6333) is the underlying vector database that stores document embeddings for semantic search.

A future **vision-model** service is planned (state: on-demand) but not yet deployed.

### Model & Inference Tuning

The `tune-agx-architect.yml` playbook configures the node specifically for its Architect role:

- **Power mode**: `nvpmodel -m 0` (MAXN — maximum performance)
- **Clock locking**: `jetson_clocks` pins CPU/GPU/DRAM clocks to their maximum frequencies
- **Service user**: `maynard`
- **Binary path**: `/opt/llama.cpp/build/bin/llama-server`
- **Model path**: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Context size**: 65 536 tokens
- **Bind**: `0.0.0.0:8080`

The systemd unit description reads: *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"*, confirming CUDA GPU acceleration is active.

---

## Deployment & Wiring

### Network Configuration

The `setup-agx-orin.yml` baseline playbook configures the node's network stack:

| Setting | Value |
|---|---|
| Static IP | 192.168.1.128/24 |
| Gateway | 192.168.1.1 |
| DNS servers | 192.168.1.2, 1.1.1.1 |
| Interface | eno1 (Wired connection 1) |

Network is managed via **NetworkManager** (`nmcli`), with the connection reloaded after any change.

### Baseline Setup Playbook

`setup-agx-orin.yml` performs the following in order:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Static IP** assignment on `eno1` using `community.general.nmcli`
3. **System updates** — apt cache refresh + safe upgrades
4. **Package install** — curl, git, htop, tmux, cmake, build-essential, python3-venv
5. **CUDA environment** — `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
6. **Power mode** — `nvpmodel -m 0` (MAXN)
7. **Clock lock service** — `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`, `WantedBy=multi-user.target`)
8. **Docker** — started and enabled

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| jetson-clocks.service | oneshot | Lock clocks at boot |
| llama-server.service | long-running | LLM inference API |
| raphael-rag.service | long-running | RAG API layer |
| qdrant.service | long-running | Vector database |

All units are enabled at boot. The `jetson-clocks.service` uses a handler pattern in the playbook to ensure `daemon_reload` fires before enabling.

### Playbook Inventory

| Playbook | Role |
|---|---|
| setup-agx-orin.yml | Baseline OS + network + CUDA |
| tune-agx-architect.yml | Inference tuning + llama-server unit |

Both target `hosts: agx-orin` with `become: true` (root escalation).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules |
| **SoC** | System on a Chip — all computing components integrated into a single chip |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated computation |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved documents for better accuracy |
| **nvgpu** | NVIDIA GPU kernel driver for Tegra-based (Jetson) platforms |
| **MAXN** | Maximum Performance power mode on Jetson devices (mode 0 in nvpmodel) |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and DRAM clocks to maximum frequency |
| **nvpmodel** | NVIDIA command-line tool to switch Jetson power modes |
| **nmcli** | Command-line interface for NetworkManager, used to configure network connections |
| **systemd** | The init system and service manager on modern Linux; manages unit files for services |
| **oneshot** | A systemd service type for tasks that run once and

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:20 AM EST.*
