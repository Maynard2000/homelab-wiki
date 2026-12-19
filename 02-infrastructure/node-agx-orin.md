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

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to 4-bit using the UD-IQ4_XS scheme. The model is split across two GGUF shards:

- `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf`

Stored under `/opt/models/UD-IQ4_XS/`, the server binds to `0.0.0.0:8080` with a **65,536-token context window** — enabling deep multi-step reasoning and long-document analysis.

### Power & Performance Tuning

The node runs at maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**`setup-agx-orin.yml`** — Baseline provisioning:

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for `maynard` user |
| Network | Ethernet `eno1` via NM, DHCP reservation |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power | `nvpmodel -m 0` + `jetson-clocks.service` |
| Docker | Started and enabled |

**`tune-agx-architect.yml`** — Inference tuning:

| Task | Detail |
|---|---|
| Power lock | `nvpmodel -m 0` + `jetson_clocks` (idempotent) |
| Systemd unit | Deploys `llama-server.service` to `/etc/systemd/system/` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/llama.cpp/build/bin/llama-server` |
| Bind | `0.0.0.0:8080`, context 65536 |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector store) | HTTP/gRPC |

### Systemd Units

All three services run as systemd units. The `llama-server.service` unit is deployed by the `tune-agx-architect.yml` playbook and configured with `After=network.target`. The `jetson-clocks.service` is a oneshot unit with `RemainAfterExit=yes`, ensuring clocks are locked early in boot before inference services start.

### Drift & Recovery

Current drift status is **present** — the node is unreachable at discovery time. When connectivity is restored, the `tune-agx-architect.yml` playbook can be re-run to reconcile any configuration drift. The defined state in `profile_infra.yaml` remains the source of truth.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated computation |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads |
| **LD_LIBRARY_PATH** | An environment variable telling the Linux dynamic linker where to find shared libraries |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and reason about language |
| **MAXN** | NVIDIA Jetson power mode 0 — maximum performance, all cores at full clock speed |
| **NM / nmcli** | NetworkManager / its command-line tool for managing network connections on Linux |
| **nGPU** | NVIDIA GPU — the integrated graphics/accelerator on the Jetson SoC |
| **nvpmodel** | NVIDIA's command-line tool for setting Jetson power modes |
| **Qdrant** | An open-source vector database used for storing and searching embeddings |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an LLM to improve accuracy |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on one package |
| **systemd** | The default init system and service manager on most modern Linux distributions |

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:21 PM EST.*
