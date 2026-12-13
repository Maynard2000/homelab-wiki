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
| qdrant | 6333 | qdrant.service | running |
| raphael-rag | 8002 | raphael-rag.service | running |
| llama-server | 8080 | llama-server.service | running |

The **llama-server** instance is loaded with model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, a quantized GGUF variant of the Qwen4 35B architecture. It binds to `0.0.0.0:8080` with a context window of **65 536 tokens**, making it suitable for long-document reasoning and multi-step strategic analysis.

**Qdrant** on port 6333 provides the vector database for the RAG pipeline, while **raphael-rag** on port 8002 serves as the retrieval-augmented generation API layer that feeds context into the inference pipeline.

### Inference Model Detail

The served model is a two-part GGUF split (`00001-of-00002`), quantized using the **UD-IQ4_XS** method. This quantization balances memory footprint against quality, allowing the 35B-parameter model to fit within the Jetson's unified memory while maintaining strong reasoning capability.

### Future Services

A **vision-model** service is planned (state: on-demand) but not yet deployed. It will leverage the Jetson's camera interfaces for edge vision tasks.

---

## Deployment & Wiring

### Network Configuration

The node is configured with a static IP via the `setup-agx-orin.yml` Ansible playbook:

| Setting | Value |
|---|---|
| Static IP | 192.168.1.128/24 |
| Gateway | 192.168.1.1 |
| DNS servers | 192.168.1.2, 1.1.1.1 |
| Interface | eno1 (Wired connection 1) |

Network configuration uses `community.general.nmcli` to set the static address on the `eno1` interface, with a conditional reload if settings change.

### Baseline Setup Playbook

The `setup-agx-orin.yml` playbook performs initial provisioning:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Static IP** assignment on `eno1`
3. **Package installation**: curl, git, htop, tmux, cmake, build-essential, python3-venv
4. **CUDA environment**: `/etc/profile.d/cuda.sh` sets `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
5. **Power mode**: `nvpmodel -m 0` sets MAXN (maximum performance)
6. **Clock locking**: A dedicated `jetson-clocks.service` runs `jetson_clocks` at boot to lock CPU/GPU clocks at maximum frequency
7. **Docker**: Ensured started and enabled

### Performance Tuning Playbook

The `tune-agx-architect.yml` playbook configures the node specifically for its Architect role:

- **Power**: Runs `nvpmodel -m 0` and `jetson_clocks` to ensure MAXN mode with locked clocks
- **llama-server systemd unit**: Deploys a custom unit file to `/etc/systemd/system/llama-server.service` with:
  - Binary: `/opt/llama.cpp/build/bin/llama-server`
  - Model path: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
  - Bind: `0.0.0.0:8080`
  - Context size: 65536
  - Service user: `maynard`

### systemd Units

| Unit | Purpose | Type |
|---|---|---|
| jetson-clocks.service | Lock clocks at boot | oneshot |
| llama-server.service | CUDA inference server | long-running |
| qdrant.service | Vector database | long-running |
| raphael-rag.service | RAG API layer | long-running |

The `jetson-clocks.service` is a `Type=oneshot` unit with `RemainAfterExit=yes`, ensuring clocks are locked once at boot and the unit stays in an "active/exited" state.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP/gRPC |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ARM64 / aarch64** | A 64-bit processor architecture used in mobile devices, embedded systems, and servers like the Jetson. Contrasts with x86_64 used in typical desktops. |
| **CUDA** | NVIDIA's parallel computing platform and API. Allows general-purpose GPU computing for tasks like ML inference. |
| **GGUF** | A file format for storing large language models, designed for use with llama.cpp. Supports quantization and efficient loading. |
| **MAXN** | NVIDIA Jetson's maximum performance power mode (mode 0). Disables power-saving throttling for sustained peak throughput. |
| **nvpmodel** | NVIDIA's command-line tool for switching power modes on Jetson devices. |
| **jetson_clocks** | A Jetson utility that locks CPU, GPU, and memory clocks to their maximum supported frequencies for consistent performance. |
| **RAG

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:46 AM EST.*
