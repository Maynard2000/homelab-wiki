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

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split across two GGUF shards. The model file resides at:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binds to `0.0.0.0:8080` with a **65,536-token context window**, making it suitable for long-context reasoning tasks that the tier-1 node's smaller model cannot handle.

### Power & Performance Tuning

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0`, and CPU/GPU clocks are pinned to maximum with `jetson_clocks`. A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Configuration**

This playbook performs initial node provisioning:

- Configures passwordless sudo for the `maynard` user
- Sets up `Wired connection 1` (interface `eno1`) via NetworkManager for DHCP reservation through Pi-hole
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) in `/etc/profile.d/cuda.sh`
- Sets Jetson power mode to MAXN and creates `jetson-clocks.service` for boot-time clock locking
- Ensures Docker is started and enabled

**2. `tune-agx-architect.yml` — Architect Role Tuning**

This playbook deploys the inference-specific configuration:

- Applies MAXN power mode and locks clocks (idempotent)
- Deploys the `llama-server.service` systemd unit configured for the Architect role
- Sets the binary path to `/opt/llama.cpp/build/bin/llama-server`
- Binds to `0.0.0.0:8080` with 65,536-token context

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (Qwen4-35B) |

### Systemd Units

| Unit | Trigger | Function |
|---|---|---|
| `jetson-clocks.service` | Boot (oneshot) | Lock clocks to max perf |
| `llama-server.service` | Boot | CUDA inference server |
| `qdrant.service` | Boot | Vector DB engine |
| `raphael-rag.service` | Boot | RAG API server |

### Network Configuration

The node uses interface `eno1` with DHCP (managed by NetworkManager). A Pi-hole DHCP reservation ensures a stable IP assignment. SSH access is configured on the standard port with the `maynard` user account.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line designation for high-performance embedded Jetson modules |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically on a network |
| **GGUF** | A binary file format optimized for storing and loading machine learning models (used by llama.cpp) |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math workloads |
| **LD_LIBRARY_PATH** | Environment variable telling the Linux dynamic linker where to find shared libraries |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and reason about language |
| **MAXN** | Maximum Performance power mode on Jetson devices — unlocks all CPU/GPU cores at peak clocks |
| **nvgpu** | NVIDIA GPU kernel driver; the accelerator interface on Jetson SoCs |
| **nvpmodel** | NVIDIA command-line tool for selecting power/performance modes on Jetson hardware |
| **Pi-hole** | Network-level ad blocker that also acts as a DHCP server for IP reservations |
| **Qdrant** | An open-source vector similarity search engine used for storing and querying embeddings |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an LLM to ground its responses |
| **SoC** | System on a Chip — all core computing components integrated onto a single circuit |
| **systemd** | The init system and service manager for Linux; manages startup, dependencies, and lifecycle of daemons |
| **UD-IQ4_XS** | A quantization format (Ultra-Dense 4-bit Extra Small) that compresses model weights to reduce memory usage |
| **Unreachable** | Drift status meaning the discovery process could not connect to the node at scan

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:33 AM EST.*
