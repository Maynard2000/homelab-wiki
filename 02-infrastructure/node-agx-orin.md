# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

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

Three systemd-managed services run on `agx-orin`, all confirmed active with zero drift:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

The **llama-server** is the primary inference endpoint, currently loaded with `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. The **raphael-rag** API provides the knowledge-retrieval layer, backed by the **Qdrant** vector database on the standard port 6333.

### Model Configuration

The `tune-agx-architect.yml` playbook configures llama-server with these key parameters:

| Parameter | Value |
|---|---|
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

The model is a **Qwen4-35B-A3B** variant using **UD-IQ4_XS** quantization — a 4-bit quantization scheme that dramatically reduces memory footprint while preserving reasoning quality. The model is split into two GGUF shards (`00001-of-00002`), loaded as a single logical model by llama.cpp.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (mode 0), unlocking all CPU and GPU cores at full clock speeds.
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking during inference.

These are applied both at playbook runtime and persisted across reboots via a dedicated `jetson-clocks.service` (see Deployment below).

---

## Deployment & Wiring

### Baseline Setup (`setup-agx-orin.yml`)

The baseline [Ansible playbook](/glossary#ansible-playbook) provisions the node from a clean state:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
2. **Network configuration** — Ethernet interface `eno1` set to DHCP via NetworkManager connection profile "Wired connection 1", designed to work with Pi-hole DHCP reservations.
3. **System packages** — installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, and `python3-venv`.
4. **CUDA environment** — writes `/etc/profile.d/cuda.sh` to export `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
5. **Power mode** — sets `nvpmodel -m 0` (MAXN) and creates a oneshot systemd unit `jetson-clocks.service` that runs `jetson_clocks` at boot (`After=multi-user.target`, `WantedBy=multi-user.target`).
6. **[Docker](/glossary#docker)** — ensures the Docker daemon is started and enabled.

### systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `jetson-clocks.service` | oneshot | Lock clocks at boot |
| `llama-server.service` | long-running | CUDA inference server |
| `raphael-rag.service` | long-running | RAG API backend |
| `qdrant.service` | long-running | Vector database |

The `llama-server.service` unit is deployed by `tune-agx-architect.yml` with a description identifying it as the "AGX Orin Qwen4-35B Architect" role, ordered `After=network.target`.

### Port Map

| Port | Service | Access |
|---|---|---|
| 8080 | llama-server | `0.0.0.0` (all interfaces) |
| 8002 | raphael-rag | internal API |
| 6333 | qdrant | internal API |

### Future Services

A **vision-model** service is planned (state: `on-demand`) with port and unit defined as inventory variables, ready for deployment when the vision-inference role is activated.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC (System on Chip) in the Jetson line, designed for edge AI workloads with integrated GPU. |
| **aarch64** | The 64-bit ARM architecture, as opposed to x86_64 used in typical desktop/server CPUs. |
| **SoC** | System on Chip — all core components (CPU, GPU, memory controller) integrated onto a single chip. |
| **GGUF** | A model file format used by llama.cpp for storing quantized language models. |
| **UD-IQ4_XS** | A 4-bit quantization scheme (Unsloth Dynamic — Importance Quantization, Extra Small) that compresses model weights while preserving quality. |
| **Qwen4-35B-A3B** | A large language model with 35 billion parameters using a Mixture-of-Experts architecture with 3B active parameters per token. |
| **Context size** | The maximum number of tokens (words/subword pieces) the model can consider at once — here 65,536

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:17 AM EST.*
