# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves the homelab as the **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/glossary#qdrant)** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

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

The **llama-server** is the inference engine. It loads the model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` from `/opt/models/UD-IQ4_XS/` and binds to `0.0.0.0:8080`. The **raphael-rag** service on port 8002 provides the retrieval-augmented generation API, backed by the **Qdrant** vector database on port 6333.

### Power & Clock Tuning

The `tune-agx-architect.yml` playbook ensures the Jetson runs at maximum performance:

- **`nvpmodel -m 0`** — sets the power mode to MAXN (maximum performance, all CPU/GPU cores active).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking during inference.

These commands run both at boot (via a dedicated `jetson-clocks.service` oneshot unit) and are re-applied by the tuning playbook whenever the Architect role is configured.

### Model Configuration

The `llama-server` systemd unit is deployed by the tuning playbook with these key parameters:

| Parameter | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind host | `0.0.0.0` |
| Bind port | `8080` |
| Context size | `65536` tokens |
| Service user | `maynard` |

The model uses **UD-IQ4_XS** quantization — a 4-bit quantization scheme that dramatically reduces memory footprint while preserving reasoning quality for the 35B-parameter Qwen4 model. The model is split into two GGUF shards (`00001-of-00002`), loaded sequentially by llama.cpp.

---

## Deployment & Wiring

### Baseline Setup Playbook

The `setup-agx-orin.yml` playbook performs initial node provisioning:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
2. **Network configuration** — sets `Wired connection 1` on interface `eno1` to DHCP (auto), relying on Pi-hole DHCP reservation for a stable IP.
3. **System updates** — apt cache refresh and safe upgrades.
4. **Package installation** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
5. **CUDA environment** — writes `/etc/profile.d/cuda.sh` to export `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
6. **Power mode** — sets `nvpmodel -m 0` (MAXN).
7. **Clock locking** — creates and enables `jetson-clocks.service` to run `jetson_clocks` at every boot.
8. **[Docker](/glossary#docker)** — ensures the Docker daemon is started and enabled.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector DB) | HTTP |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `llama-server.service` | long-running | CUDA inference server |
| `raphael-rag.service` | long-running | RAG API backend |
| `qdrant.service` | long-running | Vector database |
| `jetson-clocks.service` | oneshot | Lock clocks at boot |

### Playbook Inventory

| Playbook | Role |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning |
| `tune-agx-architect.yml` | Power tuning + llama-server deploy |

### Drift Detection

`profile_infra.yaml` compares **defined** (operator intent) against **detected** (machine-observed) state. All three services match on port and running state. The loaded model on `:8080` is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. Drift is reported as `none`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **GGUF** | A file format for storing model weights used by llama.cpp. Models can be split into multiple shards (e.g., `00001-of-00002`). |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dynamic 4-bit, Extra Small) that compresses model weights to ~4 bits per parameter, reducing memory usage while retaining reasoning capability. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given relevant documents retrieved from a vector database before generating a response, improving factual accuracy. |
| **Qdrant** | An open-source vector database

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:46 PM EST.*
