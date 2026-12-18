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

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split across two GGUF shards (`-00001-of-00002.gguf`). The model is served at **65,536-token context** for deep multi-step reasoning.

### Power & Performance Tuning

The node runs at maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum performance).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies.

A dedicated `jetson-clocks.service` ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

#### 1. `setup-agx-orin.yml` — Baseline Configuration

This playbook performs initial node provisioning:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
- **Ethernet** (`eno1`, "Wired connection 1") configured for DHCP with a Pi-hole reservation.
- **System packages** installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH and `lib64` to LD_LIBRARY_PATH).
- **Power mode** set to MAXN (`nvpmodel -m 0`).
- **`jetson-clocks.service`** deployed as a oneshot systemd unit to lock clocks at boot.
- **Docker** started and enabled.

#### 2. `tune-agx-architect.yml` — Architect Role Tuning

This playbook configures `llama-server` for the tier-2 deep strategist role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind address | `0.0.0.0:8080` |
| Context size | 65,536 tokens |

The playbook first ensures MAXN power mode and locked clocks, then deploys the `llama-server.service` systemd unit with the Architect-role configuration.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference API (OpenAI-compatible) |
| 8002 | raphael-rag | RAG knowledge retrieval API |
| 6333 | qdrant | Vector database (embeddings store) |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `llama-server.service` | long-running | CUDA inference server |
| `raphael-rag.service` | long-running | RAG API backend |
| `qdrant.service` | long-running | Vector store |
| `jetson-clocks.service` | oneshot | Lock clocks at boot |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance Jetson embedded modules (Advanced GPU eXperience). |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **GGUF** | A binary file format optimized for storing and distributing quantized language models, used by llama.cpp. |
| **GPU** | Graphics Processing Unit — a specialized electronic circuit designed to rapidly manipulate memory to accelerate matrix/math computations. |
| **LD_LIBRARY_PATH** | An environment variable specifying additional directories where the dynamic linker searches for shared libraries at runtime. |
| **LLM** | Large Language Model — a neural network trained on massive text corpora to generate and reason about human language. |
| **MAXN** | Maximum Performance — the highest power mode on Jetson devices, unlocking all CPU/GPU cores at full clock speed. |
| **nGPU** | NVIDIA GPU — the kernel-level GPU driver interface on Jetson platforms. |
| **nvpmodel** | NVIDIA Power Model — a Jetson CLI tool for selecting predefined power/performance configurations. |
| **PATH** | An environment variable listing directories the shell searches for executable programs. |
| **Pi-hole** | A network-level ad blocker that acts as a DNS sinkhole; here it also serves DHCP to assign static reservations. |
| **Qdrant** | An open-source vector similarity search engine used to store and query embeddings for RAG retrieval. |
| **RAG** | Retrieval-Augmented Generation — a technique that augments LLM responses by fetching relevant context from an external knowledge store before generation. |
| **SoC** | System on a Chip — an integrated circuit combining a CPU, GPU, memory controller, and I/O on a single substrate. |
| **systemd** | The default init system and service manager on most modern Linux

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:47 PM EST.*
