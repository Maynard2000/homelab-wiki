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

Three services are defined and enabled on the node:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD) to support the vision-inference role.

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter model quantized to UD-IQ4_XS format, split across two GGUF shards. The model is served at port `8080` with a **65,536-token context window**, optimized for deep multi-step reasoning rather than fast code completion.

### RAG Stack

- **Qdrant** (port `6333`) — vector database for semantic search and embedding storage.
- **raphael-rag** (port `8002`) — API layer that orchestrates retrieval-augmented generation, feeding context from Qdrant into the inference pipeline.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

**1. `setup-agx-orin.yml` — Baseline Configuration**

This playbook performs initial provisioning:

- **Passwordless sudo** for the `maynard` user via `/etc/sudoers.d/maynard`.
- **Network setup** — configures `Wired connection 1` on interface `eno1` via `nmcli` for DHCP reservation through Pi-hole.
- **Package installation** — installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, and `python3-venv`.
- **CUDA environment** — writes `/etc/profile.d/cuda.sh` to set `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
- **Power mode** — sets `nvpmodel -m 0` (MAXN mode) for maximum performance.
- **Clock locking** — creates a `jetson-clocks.service` systemd unit that runs `jetson_clocks` on boot to lock CPU/GPU clocks at maximum.
- **Docker** — ensures the Docker daemon is started and enabled.

**2. `tune-agx-architect.yml` — Inference Tuning**

This playbook configures the node specifically for its Architect role:

- **Power & clocks** — re-applies `nvpmodel -m 0` and `jetson_clocks` to ensure MAXN mode.
- **llama-server systemd unit** — deploys a custom unit file to `/etc/systemd/system/llama-server.service` with the following key parameters:

| Parameter | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind host | `0.0.0.0` |
| Bind port | `8080` |
| Context size | `65536` |
| Service user | `maynard` |

The unit is configured with `After=network.target` to ensure network availability before inference starts.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector DB / embeddings |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (Qwen4-35B) |

### Systemd Units

| Unit | Purpose |
|---|---|
| `jetson-clocks.service` | Locks clocks at boot (oneshot) |
| `llama-server.service` | CUDA inference server |
| `qdrant.service` | Vector database |
| `raphael-rag.service` | RAG orchestration API |

### Drift & Remediation

The node currently shows `drift: present` with `detected: unreachable`. When the node comes back online, re-run discovery to reconcile detected state against defined intent. The `tune-agx-architect.yml` playbook can be re-applied idempotently to restore the inference configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single chip. |
| **GPU** | Graphics Processing Unit — a processor optimized for parallel workloads like AI inference. |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents from a vector store into an LLM's context to improve answer accuracy. |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized LLM weights used by llama.cpp. |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit Extra Small) that compresses model weights to ~4 bits per parameter, reducing memory usage at minimal quality loss. |
| **Context window** | The maximum number of tokens (word fragments) an LLM can consider at once — here 65,536 tokens (~50K words). |
| **MAXN** | Maximum Performance power mode on Jetson devices (`nvpmodel -m 0`), unlocking all CPU/GPU cores at full clock. |
| **jet

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:04 PM EST.*
