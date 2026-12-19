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
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split across two GGUF shards. The model path is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

Key inference parameters (from `tune-agx-architect.yml`):

| Parameter | Value |
|---|---|
| Bind host | `0.0.0.0` |
| Bind port | `8080` |
| Context size | 65,536 tokens |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Service user | `maynard` |

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking.

Both commands run at provisioning time and are re-applied on every boot via a dedicated `jetson-clocks.service` systemd unit (Type=oneshot, `After=multi-user.target`).

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**`setup-agx-orin.yml`** — Baseline provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up `Wired connection 1` (interface `eno1`) via NetworkManager for DHCP reservation with Pi-hole
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment (`PATH` and `LD_LIBRARY_PATH`) via `/etc/profile.d/cuda.sh`
- Sets power mode to MAXN and creates `jetson-clocks.service` for boot-time clock locking
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** — Inference tuning:

- Re-applies MAXN power mode and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit configured for the Architect role (Qwen4-35B, 65K context, bound to `0.0.0.0:8080`)

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit | Purpose |
|---|---|
| `llama-server.service` | CUDA inference server (Qwen4-35B Architect) |
| `qdrant.service` | Vector database for RAG retrieval |
| `raphael-rag.service` | RAG API layer |
| `jetson-clocks.service` | Boot-time clock lock (oneshot) |

### Drift & Remediation

The node currently reports `drift: present` with `detected: unreachable`. When the node comes back online, discovery should confirm all three services running and the Qwen4-35B model loaded on port 8080. If drift persists, re-run both playbooks against the `agx-orin` host group.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its Jetson embedded AI computing platforms |
| **ARM64 / aarch64** | A 64-bit processor architecture commonly used in mobile/embedded devices; the Jetson uses this instead of x86 |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **Docker** | A containerization platform that packages applications into portable, isolated containers |
| **GGUF** | A file format for storing large language models optimized for use with llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math, repurposed for AI inference |
| **nvgpu** | NVIDIA's kernel-level GPU driver module for Jetson devices |
| **nvpmodel** | NVIDIA command-line tool to set power/performance modes on Jetson boards |
| **Pi-hole** | A network-level ad blocker that also acts as a DNS server and DHCP manager |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents to an LLM to improve accuracy |
| **SoC** | System on a Chip — all core computing components integrated onto a single circuit board |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **UD-IQ4_XS** | An ultra-dense 4-bit quantization format that compresses model weights to reduce memory usage |
| **jetson

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:43 AM EST.*
