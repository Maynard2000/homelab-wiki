# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](#learning-corner)** pipeline (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time, so detected roles and services are empty. The defined intent remains authoritative.

## Configuration & Components

### Services

Three services are defined and enabled on the node:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | qdrant.service | enabled |
| raphael-rag | 8002 | raphael-rag.service | enabled |
| llama-server | 8080 | llama-server.service | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` runs **Qwen4-35B-A3B** quantised to `UD-IQ4_XS` format (split across two GGUF shards). The model path is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

Context window is set to **65 536 tokens**, bound to `0.0.0.0:8080`.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the SoC to MAXN power mode (all CPU/GPU cores active at rated clocks).
- **`jetson_clocks`** — locks CPU, GPU, and memory frequencies to their maximum values, preventing dynamic downclocking during inference bursts.

These are applied both at runtime (via the tune playbook) and at boot (via a dedicated `jetson-clocks.service` oneshot unit).

## Deployment & Wiring

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The initial provisioning playbook configures the node from a fresh JetPack install:

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | Ethernet `eno1` via nmcli, DHCP reservation via Pi-hole |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot, multi-user.target) |
| Docker | Started and enabled |

### Architect Tuning Playbook (`tune-agx-architect.yml`)

This playbook deploys the production `llama-server.service` systemd unit:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target

[Service]
ExecStart=/opt/llama.cpp/build/bin/llama-server \
  --model /opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf \
  --host 0.0.0.0 --port 8080 --ctx-size 65536

[Install]
WantedBy=multi-user.target
```

The service runs as user `maynard` with `become: true` in the playbook.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (OpenAI-compat) |

### Connectivity Note

The node is currently **unreachable** at discovery time (`registered: false`, `status.detected: unreachable`). SSH access is configured via the inventory's `ssh_port` variable. Once online, the detected state should reconcile with the defined intent (all three services running, Qwen4-35B loaded on :8080).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a vector store before generating a response, grounding its output in factual data. |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp to store quantised model weights in a single (or sharded) file. |
| **UD-IQ4_XS** | A quantisation scheme (Ultra-Dense 4-bit eXtreme Small) that compresses model weights to ~4 bits per parameter, drastically reducing memory usage at a minor quality cost. |
| **MAXN** | Maximum Power Now — the highest power mode on Jetson devices, unlocking all CPU/GPU cores at full clock speed. |
| **nvpmodel** | NVIDIA Power Model — a Jetson CLI tool that switches between predefined power profiles (e.g., mode 0 = MAXN). |
| **jetson_clocks** | A Jetson utility that locks CPU, GPU, and EMC (external memory controller) frequencies to their maximum, eliminating dynamic voltage/frequency scaling. |
| **nvgpu** | NVIDIA GPU kernel driver — the driver stack that exposes the Jetson's integrated GPU to CUDA workloads. |
| **aarch64** | ARM 64-bit instruction set architecture — the CPU architecture of the Jetson AGX Orin's Cortex-A78AE cores. |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single die. |
| **nmcli** | Network Manager Command Line Interface — tool for configuring network connections on Linux systems using NetworkManager. |
| **Drift** | The difference between *defined* intent (what the operator wants) and *detected* state (what the machine actually reports). Drift signals mis

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:44 PM EST.*
