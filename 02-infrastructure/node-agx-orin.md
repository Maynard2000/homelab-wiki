# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag [API](/glossary#api) — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: none` — all defined services are detected as running and match intent.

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
| Detected (live) | tier-2-deep-strategist, edge-ai-worker |
| Future (planned) | vision-inference, ml-offload |

---

## Configuration & Components

### Services

Three systemd-managed services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

A future **vision-model** service is planned (on-demand, port and unit TBD in inventory).

### Inference Model

The `llama-server` instance runs **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split across two GGUF shards (`00001-of-00002`). Key parameters from the tuning playbook:

| Parameter | Value |
|---|---|
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Context size | 65,536 tokens |
| Bind address | `0.0.0.0:8080` |
| Service user | `maynard` |

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at max frequency).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking during inference.

These are applied both at boot (via a dedicated `jetson-clocks.service` oneshot unit) and re-applied during tuning playbook runs.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via NetworkManager for DHCP reservation with Pi-hole
- CUDA environment variables set in `/etc/profile.d/cuda.sh` (PATH + LD_LIBRARY_PATH)
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- [Docker](/glossary#docker) service enabled and started
- Safe [apt](/glossary#apt) upgrades applied

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector store) | HTTP/gRPC |

### Systemd Units

| Unit file | Purpose |
|---|---|
| `llama-server.service` | CUDA inference server for Qwen4-35B |
| `raphael-rag.service` | RAG knowledge-retrieval API |
| `qdrant.service` | Vector database engine |
| `jetson-clocks.service` | Oneshot: lock clocks at boot |

The `llama-server.service` unit is deployed by `tune-agx-architect.yml` and configured with `After=network.target`, running as user `maynard` with the model path and context size baked into the unit's `ExecStart`.

### Ansible Playbooks

| Playbook | Role |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, packages, CUDA, Docker) |
| `tune-agx-architect.yml` | Power tuning + llama-server unit deployment |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation). The tuning playbook is idempotent — it re-deploys the systemd unit file and re-applies power settings on each run.

### Drift Detection

`profile_infra.yaml` compares **defined** (operator intent) against **detected** (machine-observed) state. All three services match: defined as enabled, detected as running on the correct ports. The loaded model on port 8080 is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. Drift is **none**.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC (System on Chip) designed for edge AI and robotics workloads. |
| **aarch64** | The 64-bit ARM architecture, as opposed to x86_64 used in typical desktops/servers. |
| **SoC** | System on Chip — all major computing components (CPU, GPU, memory controller) integrated onto a single chip. |
| **GGUF** | A file format for storing quantized large language models, optimized for use with llama.cpp. |
| **UD-IQ4_XS** | An ultra-dense 4-bit quantization scheme that compresses model weights significantly while preserving quality. |
| **CUDA** | NVIDIA's parallel computing platform and API, enabling GPU-accelerated general-purpose computation. |
| **nvgpu** | The NVIDIA GPU kernel driver module on Linux, responsible for hardware acceleration. |
| **nvpmodel** | NVIDIA command-line tool to set power modes on Jetson devices (mode 0 = MAXN, maximum performance). |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum frequency, disabling dynamic scaling. |
| **RAG** | Retrieval-Augmented Generation —

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:54 PM EST.*
