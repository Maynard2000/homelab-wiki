# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on an ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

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

Three services run persistently on `agx-orin`, all enabled at boot and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | qdrant.service | running |
| raphael-rag | 8002 | raphael-rag.service | running |
| llama-server | 8080 | llama-server.service | running |

A future **vision-model** service is planned (on-demand state) but not yet deployed.

### Inference Model

The `llama-server` instance runs the **Qwen4-35B-A3B-UD-IQ4_XS** model (a two-part GGUF split: `00001-of-00002`). Key parameters from the tuning playbook:

- **Context size:** 65 536 tokens
- **Bind:** `0.0.0.0:8080` (all interfaces)
- **Binary path:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Service user:** `maynard`

### Power & Performance Tuning

The node is locked to maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full clock.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) and re-applied by the `tune-agx-architect.yml` playbook on demand.

---

## Deployment & Wiring

### Network Configuration

The baseline setup playbook (`setup-agx-orin.yml`) configures:

| Setting | Value |
|---|---|
| Static IP | 192.168.1.128/24 |
| Gateway | 192.168.1.1 |
| DNS | 192.168.1.2, 1.1.1.1 |
| Interface | eno1 ("Wired connection 1") |

Network is managed via **NetworkManager** (`nmcli`). The playbook sets the static address, then reloads the connection if changes were made.

### Baseline Setup Playbook

`setup-agx-orin.yml` performs initial provisioning:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Static IP** assignment via `nmcli`
- **APT packages:** curl, git, htop, tmux, cmake, build-essential, python3-venv
- **CUDA environment:** `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
- **Power mode:** `nvpmodel -m 0` (MAXN)
- **Clock locking:** `jetson-clocks.service` created and enabled
- **Docker:** started and enabled

### Tuning Playbook

`tune-agx-architect.yml` re-applies performance settings and deploys the `llama-server` systemd unit with the full Architect-role configuration (65K context, CUDA inference, model path). This is the authoritative unit file for the inference service.

### Systemd Units

| Unit | Purpose | Type |
|---|---|---|
| jetson-clocks.service | Lock clocks at boot | oneshot |
| llama-server.service | CUDA inference server | long-running |
| qdrant.service | Vector database | long-running |
| raphael-rag.service | RAG API backend | long-running |

All units are enabled at boot. The `llama-server` unit is deployed by the tuning playbook and runs after `network.target`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector store) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **AGX Orin** | NVIDIA's high-end Jetson module with an Ampere-generation GPU, designed for edge AI workloads |
| **aarch64** | 64-bit ARM architecture; the CPU instruction set on the Jetson |
| **SoC** | System on a Chip — all core functions (CPU, GPU, memory controller) integrated into one package |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface, used on Tegra/Jetson platforms |
| **GGUF** | A quantized model file format used by llama.cpp for efficient CPU/GPU inference |
| **IQ4_XS** | A quantization scheme (importance-matrix 4-bit extra-small) reducing model size with minimal quality loss |
| **RAG** | Retrieval-Augmented Generation — combining a vector database lookup with LLM generation for grounded answers |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated computation |
| **MAXN** | Maximum Performance power mode on Jetson devices (mode 0 in `nvpmodel`) |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum frequency |
| **nvpmodel** | NVIDIA tool for selecting Jetson power modes (performance vs. power-saving) |
| **systemd** | The init system and service manager on Linux; manages boot-time services |
| **oneshot** | A systemd service type that runs once and exits (used for setup

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:06 PM EST.*
