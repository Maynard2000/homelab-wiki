# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on an ARM64 architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the Qwen4-35B model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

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

Three services run persistently on `agx-orin`, all enabled at boot and confirmed running:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| llama-server | 8080 | llama-server.service | LLM inference (Qwen4-35B) |
| raphael-rag | 8002 | raphael-rag.service | RAG API endpoint |
| qdrant | 6333 | qdrant.service | Vector database |

The currently loaded model is **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf**, served from `/opt/models/UD-IQ4_XS/`. This is a quantized GGUF model optimized for the Jetson's memory constraints.

### llama-server Configuration

The `tune-agx-architect.yml` playbook configures llama-server with these key parameters:

- **Binary**: `/opt/llama.cpp/build/bin/llama-server`
- **Bind**: `0.0.0.0:8080` (all interfaces)
- **Context size**: 65 536 tokens
- **Service user**: `maynard`
- **Power mode**: MAXN (mode 0) with locked clocks via `jetson_clocks`

The systemd unit is deployed to `/etc/systemd/system/llama-server.service` with a description identifying it as the "AGX Orin Qwen4-35B Architect" inference server.

### Network Configuration

The baseline setup playbook (`setup-agx-orin.yml`) configures:

- **Static IP**: `192.168.1.128/24`
- **Gateway**: `192.168.1.1`
- **DNS**: `192.168.1.2`, `1.1.1.1`
- **Interface**: `eno1` (Wired connection 1 via NetworkManager)

---

## Deployment & Wiring

### Playbooks

Two Ansible playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, networking, packages |
| `tune-agx-architect.yml` | llama-server tuning for Architect role |

### Baseline Setup (`setup-agx-orin.yml`)

The setup playbook performs these tasks in order:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Static IP** assignment via `nmcli` on interface `eno1`
3. **System updates** — apt cache refresh and safe upgrades
4. **Package install** — curl, git, htop, tmux, cmake, build-essential, python3-venv
5. **CUDA environment** — `/etc/profile.d/cuda.sh` sets PATH and LD_LIBRARY_PATH
6. **Power mode** — `nvpmodel -m 0` (MAXN)
7. **Clock locking** — systemd oneshot service `jetson-clocks.service` runs `jetson_clocks` at boot
8. **Docker** — started and enabled

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| jetson-clocks.service | oneshot | multi-user.target |
| llama-server.service | long-running | network.target |
| qdrant.service | long-running | boot |
| raphael-rag.service | long-running | boot |

The `jetson-clocks.service` uses `RemainAfterExit=yes` so the system tracks it as active after the one-shot clock lock completes.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

All services bind to `0.0.0.0`, making them accessible from other homelab nodes. The tier-1 node and other consumers reach inference at `192.168.1.128:8080` and RAG at `192.168.1.128:8002`.

### Drift Status

Current drift is **none** — all detected services match defined intent. The node is fully converged with its declared configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated into a single chip |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and GPU programming model |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized language models used by llama.cpp |
| **RAG** | Retrieval-Augmented Generation — technique where an LLM fetches relevant documents from a vector store before generating responses |
| **LLM** | Large Language Model — AI model trained on massive text corpora to generate and reason about language |
| **nvpmodel** | NVIDIA power model utility — sets the Jetson's power/performance mode (mode 0 = MAXN, maximum performance) |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to their maximum frequencies for consistent peak performance |
| **MAXN** | Maximum performance power mode on Jetson devices — all cores and GPU run at full clock speed |
| **nmcli** | NetworkManager command-line interface — tool for configuring network connections on Linux |
| **aarch64** | 64-bit ARM architecture — the instruction set used by the Jetson AGX Orin's processor |
| **nvgpu** | NVIDIA GPU driver interface on Tegra/Jetson platforms |
| **systemd** | Init system and service manager for Linux — handles boot, service lifecycle, and dependencies |
| **oneshot** | A systemd service type that runs once and

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:24 PM EST.*
