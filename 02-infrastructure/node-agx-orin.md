# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — Qdrant vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

---

## Configuration & Components

### Services

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| qdrant | 6333 | `qdrant.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to 4-bit using the UD-IQ4_XS method. The model is split across two GGUF shards:

- `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf`

Model files reside at `/opt/models/UD-IQ4_XS/`. The server binary is at `/opt/llama.cpp/build/bin/llama-server`, built from source with CUDA support for the Orin GPU.

### Power & Performance Tuning

The node runs at maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic scaling.

A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Network Configuration

The node uses a wired Ethernet connection (`eno1`) managed by NetworkManager. The connection profile "Wired connection 1" is set to DHCP (`method4: auto`), relying on a Pi-hole DHCP reservation for a stable IP assignment.

### Systemd Units

| Unit | Purpose | Type |
|---|---|---|
| `llama-server.service` | CUDA inference server (Architect role) | long-running |
| `qdrant.service` | Vector database for RAG | long-running |
| `raphael-rag.service` | RAG API layer | long-running |
| `jetson-clocks.service` | Lock clocks at boot | oneshot |

The `llama-server.service` unit is deployed by the `tune-agx-architect.yml` playbook. It binds to `0.0.0.0:8080` with a context size of 65,536 tokens, running as user `maynard`.

### Ansible Playbooks

Two playbooks manage this node:

**`setup-agx-orin.yml`** — Baseline provisioning:
- Configures passwordless sudo for user `maynard`
- Sets up Ethernet via `nmcli` for DHCP reservation
- Applies safe apt upgrades
- Installs build tools: `curl`, `git`, `cmake`, `build-essential`, `python3-venv`, `htop`, `tmux`
- Configures CUDA environment variables in `/etc/profile.d/cuda.sh`
- Sets MAXN power mode and creates `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** — Role-specific tuning:
- Applies `nvpmodel -m 0` and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit configured for the Architect role (Qwen4-35B, 65K context, port 8080)

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector store) | HTTP/gRPC |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC for edge AI, based on ARM architecture with integrated GPU |
| **RAG** | Retrieval-Augmented Generation — a technique that combines LLM inference with a vector database to ground responses in curated knowledge |
| **GGUF** | A model file format used by llama.cpp for storing quantized language models |
| **UD-IQ4_XS** | A quantization method (Unsloth Dynamic 4-bit Extra Small) that compresses model weights to ~4 bits per parameter while preserving quality |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated computation |
| **nvgpu** | NVIDIA's kernel-mode GPU driver module for Jetson devices |
| **nvpmodel** | NVIDIA command-line tool to set power/performance modes on Jetson devices |
| **jetson_clocks** | NVIDIA utility that locks all Jetson clocks (CPU, GPU, memory) to maximum frequency |
| **MAXN** | Maximum Performance mode (mode 0) on Jetson — highest power draw, all cores active |
| **systemd** | The init system and service manager used on most modern Linux distributions |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks) |
| **nmcli** | Command-line interface for NetworkManager, used to configure network connections |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically |
| **Pi-hole** | Network-level ad blocker that also acts as a DHCP server |
| **aarch64** | 64-bit ARM architecture (also called ARMv8-A or ARM64) |
| **SoC** | System

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:58 AM EST.*
