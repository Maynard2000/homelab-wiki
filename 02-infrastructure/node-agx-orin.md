# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — **Qdrant** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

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

---

## Configuration & Components

### Services

Three systemd services are defined and enabled on `agx-orin`:

| Service | Port | Unit File | State |
|---|---|---|---|
| Qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port/unit TBD).

### Inference Model

The `llama-server` instance is tuned for the **Architect** role via the `tune-agx-architect.yml` playbook:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080`
- **Context size:** 65,536 tokens
- **Service user:** `maynard`

The model is a two-shard GGUF file; the first shard is referenced in the loaded-models status. The server binds to all interfaces, making it reachable from other homelab nodes.

### Power & Clock Management

The node runs at **maximum performance** through two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

Both are applied at baseline setup and re-applied by the tune playbook. A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clocks are locked on every boot after `multi-user.target`.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**`setup-agx-orin.yml`** — Baseline provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up `Wired connection 1` (interface `eno1`) via `nmcli` for DHCP reservation with Pi-hole
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment variables in `/etc/profile.d/cuda.sh` (PATH + LD_LIBRARY_PATH)
- Sets power mode to MAXN and deploys `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** — Inference tuning:

- Re-applies `nvpmodel -m 0` and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit with Architect-role parameters (model path, context size, bind address)

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | Qdrant | Vector DB (RAG store) |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (Qwen4-35B) |

### Network Configuration

The Ethernet interface `eno1` is managed via NetworkManager (`nmcli`) under the connection profile `Wired connection 1`. It uses DHCP (`method4: auto`) with no static IP, gateway, or DNS overrides — the Pi-hole DHCP reservation handles address assignment. The connection is reloaded (`nmcli con up`) only when settings change.

### Drift & Reconciliation

The `profile_infra.yaml` status block shows:

- **Defined:** active (operator intent)
- **Detected:** unreachable (last discovery)
- **Drift:** present

When the node comes back online, discovery will re-populate the `detected` roles and services. The RAG knowledge hits confirm that when reachable, all three services (qdrant, raphael-rag, llama-server) are observed running with the Qwen4-35B model loaded — matching the defined intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC (System on Chip) for edge AI and robotics workloads |
| **aarch64** | 64-bit ARM architecture; the instruction set used by the Jetson's CPU |
| **SoC** | System on Chip — all computing components integrated onto a single chip |
| **nvgpu** | NVIDIA GPU driver/kernel module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents to an LLM before inference |
| **Qdrant** | An open-source vector database used to store and search document embeddings |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dequantized, 4-bit extra-small) that compresses model weights |
| **llama-server** | The HTTP inference server from the llama.cpp project, exposing an OpenAI-compatible API |
| **MAXN** | Maximum Power Mode on Jetson — unlocks all CPU/GPU clocks for peak performance |
| **nvpmodel** | NVIDIA command-line tool to set power modes on Jetson devices |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum frequency |
| **nmcli** | Command-line interface for NetworkManager, used to configure network connections |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated computation |
| **LD_LIBRARY_PATH** | Environment variable telling the dynamic

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:20 PM EST.*
