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

Three systemd-managed services run on `agx-orin`, all defined as `enabled` and detected as `running`:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | LLM inference (Qwen4-35B) |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API backend |
| qdrant | 6333 | `qdrant.service` | Vector database |

The loaded model is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080.

### Model & Inference Configuration

The `tune-agx-architect.yml` playbook defines the llama-server configuration:

| Parameter | Value |
|---|---|
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

The model uses **[UD-IQ4_XS](/glossary#ud-iq4-xs) quantization** split across two [GGUF](/glossary#gguf) shards, enabling the 35B-parameter Qwen4 model to fit within the Jetson's unified memory. The 65K context window supports deep multi-step reasoning chains.

### Power & Performance Tuning

The node runs at maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum performance)
2. **`jetson_clocks`** — locks CPU/GPU/EMC clocks to their maximum frequencies

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) and re-applied by the `tune-agx-architect.yml` playbook before deploying the llama-server unit.

### Future Services

A **vision-model** service is planned (state: `on-demand`) but not yet deployed. Its port and unit are parameterized in the inventory but not yet resolved.

---

## Deployment & Wiring

### Baseline Setup (`setup-agx-orin.yml`)

The [Ansible playbook](/glossary#ansible-playbook) performs initial provisioning:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Network** — configures `Wired connection 1` on interface `eno1` via DHCP (for Pi-hole reservation)
3. **Packages** — installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
4. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
5. **Power mode** — sets MAXN and creates `jetson-clocks.service` for boot-time clock locking
6. **Docker** — ensures Docker daemon is started and enabled

### Architect Tuning (`tune-agx-architect.yml`)

This playbook reconfigures [llama-server](/glossary#llama-server) for the Architect role:

1. Applies `nvpmodel -m 0` and `jetson_clocks` (idempotent)
2. Deploys the systemd unit to `/etc/systemd/system/llama-server.service` with the Qwen4-35B model path, 65K context, and `0.0.0.0:8080` bind

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (API) |
| 8080 | llama-server | HTTP (inference) |

### Drift Monitoring

`profile_infra.yaml` continuously compares **defined** (operator intent) vs. **detected** (machine reality) states. Current status: all three services match — no drift. The `loaded_models` field confirms the correct GGUF shard is active on port 8080.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ARM64 / aarch64** | A processor architecture using 64-bit ARM instructions, common in embedded and mobile devices (unlike x86_64 used in desktops). |
| **CUDA** | NVIDIA's parallel computing platform and API that lets software use the GPU for general-purpose processing (not just graphics). |
| **GGUF** | A file format for storing large language models, designed for efficient loading with llama.cpp. Models can be split into multiple shards. |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit eXtra Small) that compresses model weights to ~4 bits per parameter, reducing memory usage at some quality cost. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before generating a response, grounding answers in real data. |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings used in RAG pipelines. |
| **nvpmodel** | NVIDIA's command-line tool for setting power modes on Jetson devices, trading performance for power consumption. |
| **jetson_clocks** | A Jetson utility that locks CPU, GPU, and memory clocks to their maximum supported frequencies for consistent peak performance. |
| **MAXN** | The highest power mode on Jetson AGX Orin (mode 0), enabling all CPU cores and GPU

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:16 PM EST.*
