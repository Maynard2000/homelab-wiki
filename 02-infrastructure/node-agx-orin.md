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

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split into two GGUF shards. The tuning playbook (`tune-agx-architect.yml`) configures it with:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080`
- **Context size:** 65,536 tokens
- **Service user:** `maynard`

### Power & Performance Tuning

The node runs at maximum performance through two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum performance).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies.

Both are applied at boot via a dedicated `jetson-clocks.service` systemd unit (oneshot, `RemainAfterExit=yes`, `WantedBy=multi-user.target`).

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**`setup-agx-orin.yml`** — Baseline provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up `Wired connection 1` (interface `eno1`) via `nmcli` for DHCP reservation with Pi-hole
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment (`/etc/profile.d/cuda.sh`) — adds `/usr/local/cuda/bin` to PATH and `/usr/local/cuda/lib64` to `LD_LIBRARY_PATH`
- Sets MAXN power mode and creates the `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** — Inference tuning:

- Re-applies `nvpmodel -m 0` and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit configured for the Architect role (Qwen4-35B, 65K context, CUDA inference)

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector DB) | HTTP/gRPC |

### Systemd Units

| Unit | Purpose |
|---|---|
| `llama-server.service` | CUDA inference server (Qwen4-35B Architect) |
| `raphael-rag.service` | RAG API backend |
| `qdrant.service` | Vector database |
| `jetson-clocks.service` | Boot-time clock lock (oneshot) |

### Network

The node uses interface `eno1` with connection name `Wired connection 1`, configured for DHCP (auto) with a Pi-hole DNS reservation. SSH access uses the standard port defined in inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC (System on Chip) designed for edge AI and robotics workloads. |
| **aarch64** | The 64-bit ARM processor architecture — the instruction set used by the Jetson's CPU. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant context before generating a response. |
| **GGUF** | A file format for storing quantized large language models, optimized for the llama.cpp inference framework. |
| **UD-IQ4_XS** | A specific quantization scheme (Ultra-Dense 4-bit Extra Small) that compresses model weights to reduce memory usage while preserving quality. |
| **nvgpu** | NVIDIA's GPU driver/kernel module for Jetson platforms. |
| **nvpmodel** | NVIDIA command-line tool to set power/performance modes on Jetson devices. |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks at maximum frequency for consistent peak performance. |
| **MAXN** | The highest power mode on Jetson devices (mode 0), enabling all CPU cores and maximum GPU frequency. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **systemd** | The init system and service manager on Linux — responsible for starting, stopping, and managing daemons. |
| **oneshot** | A systemd service type for tasks that run once and exit (as opposed to long-running daemons). |
| **nmcli** | Command-line interface for NetworkManager, used to configure network connections on Linux. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **Pi-hole** | A network-level ad blocker that also acts as a DNS server, used here for DNS reservation. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:12 AM EST.*
