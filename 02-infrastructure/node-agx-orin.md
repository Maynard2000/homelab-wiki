# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

---

## Configuration & Components

### Services

Three services are defined and managed via systemd on `agx-orin`:

| Service | Port | Unit | State |
|---|---|---|---|
| Qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port/unit TBD).

### Inference Model

The `llama-server` instance runs **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter Mixture-of-Experts model quantised to IQ4_XS format. Key inference parameters from the tuning playbook:

| Parameter | Value |
|---|---|
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Context size | 65 536 tokens |
| Bind | `0.0.0.0:8080` |
| Service user | `maynard` |

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking.

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clock locking survives reboots.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Static Ethernet** on `eno1` ("Wired connection 1") configured for DHCP reservation via Pi-hole
- **CUDA environment** exported in `/etc/profile.d/cuda.sh` (`PATH` + `LD_LIBRARY_PATH`)
- **Baseline packages**: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- **Docker** started and enabled

---

## Deployment & Wiring

### Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Full baseline provisioning (network, packages, CUDA, power) |
| `tune-agx-architect.yml` | Deploy tuned `llama-server` systemd unit for Architect role |

### Systemd Units

**`llama-server.service`** — deployed by `tune-agx-architect.yml`:

- Description: *llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)*
- Ordering: `After=network.target`
- Runs as user `maynard`
- Binds to `0.0.0.0:8080` with 65 536-token context

**`jetson-clocks.service`** — deployed by `setup-agx-orin.yml`:

- Type: `oneshot`, `RemainAfterExit=yes`
- ExecStart: `/usr/bin/jetson_clocks`
- Wanted by `multi-user.target`

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM inference) | HTTP |

### Connectivity Notes

- SSH access uses the standard port (defined in inventory as `${INVENTORY.agx-orin.ssh_port}`).
- The node is currently **unreachable** at discovery time (`registered: false`, `detected: unreachable`). All defined services and roles remain the authoritative intent.
- Ethernet interface `eno1` is configured for DHCP with a Pi-hole reservation, ensuring a stable IP for Ansible targeting.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before answering, grounding responses in real data. |
| **SoC** | System on a Chip — all core computing components (CPU, GPU, memory controller) integrated onto a single chip. |
| **nvgpu** | NVIDIA GPU driver/kernel module for Jetson platforms, enabling CUDA compute on ARM-based SoCs. |
| **MoE** | Mixture of Experts — a model architecture where only a subset of "expert" sub-networks activate per token, giving large capacity with lower compute cost. |
| **IQ4_XS** | A quantisation format (4-bit, extra-small) used in GGUF models to reduce memory footprint while preserving quality. |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp for storing quantised model weights and metadata. |
| **MAXN** | Maximum Performance power mode on Jetson devices (`nvpmodel -m 0`), unlocking all hardware resources. |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum, preventing thermal throttling or dynamic downclocking. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **systemd** | The init system and service manager on Linux; manages unit

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:46 PM EST.*
