# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/glossary#rag)** pipeline — **Qdrant** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a two-shard GGUF model quantized with UD-IQ4_XS. The model path is `/opt/models/UD-IQ4_XS/`, and the binary lives at `/opt/llama.cpp/build/bin/llama-server`. The server binds to `0.0.0.0:8080` with a context window of **65,536 tokens**, making it the homelab's primary deep-reasoning engine.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at maximum frequency).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking during inference.

These are applied both at provisioning time and re-applied in the tuning playbook to ensure consistency.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning |
| `tune-agx-architect.yml` | Inference tuning & service deploy |

**`setup-agx-orin.yml`** performs initial node configuration:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
2. **Ethernet** — configures "Wired connection 1" on interface `eno1` with DHCP (method4: auto) for Pi-hole DNS reservation.
3. **Package installs** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
4. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
5. **Power mode** — runs `nvpmodel -m 0` (MAXN).
6. **Clock locking** — creates `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) to run `jetson_clocks` at every boot via `multi-user.target`.
7. **Docker** — ensures the Docker daemon is started and enabled.

**`tune-agx-architect.yml`** deploys the production `llama-server.service` unit file to `/etc/systemd/system/llama-server.service` with the Architect role configuration (Qwen4-35B, 65536 context, CUDA inference). It also re-applies MAXN power mode and clock locks before service deployment.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Services

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | `multi-user.target` |
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | system default |
| `raphael-rag.service` | long-running | system default |

### Drift & Reconciliation

The `profile_infra.yaml` snapshot (2026-12-03) shows `detected: unreachable` with `drift: present`. This means discovery could not reach the node at scan time. The **defined** state (all three services enabled, Qwen4-35B loaded) is the authoritative intent. Once the node is reachable again, a discovery refresh should confirm alignment or flag any divergence between defined and detected state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's "Automotive/GPU eXtended" product line for embedded AI computing |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the Jetson uses this instead of x86 |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated workloads |
| **GGUF** | A file format for storing large language models optimized for llama.cpp inference |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit eXtreme Small) that compresses model weights to reduce memory usage |
| **Qdrant** | An open-source vector database used for storing and searching embeddings |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an LLM to improve factual accuracy |
| **nvpmodel** | NVIDIA's Jetson utility for selecting power/performance modes |
| **jetson_clocks** | A Jetson utility that locks CPU/GPU/memory clocks to maximum frequency |
| **MAXN** | The highest power mode on Jetson devices (mode 0), enabling all cores at full speed |
| **systemd** | The init system and service

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:32 PM EST.*
