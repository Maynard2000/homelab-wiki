# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves the homelab as the **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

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

Three systemd-managed services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

A future **vision-model** service is planned (on-demand) but not yet deployed.

### LLM Inference (llama-server)

The `llama-server` service runs the llama.cpp CUDA inference server tuned for the Architect role via the `tune-agx-architect.yml` playbook. Key parameters:

| Setting | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

The model is a **Qwen4-35B-A3B** in UD-IQ4_XS quantization, split into two [GGUF](/glossary#gguf) shards. The server binds to all interfaces on port 8080, making it reachable from other homelab nodes.

### Power & Clock Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum performance).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies.

These commands run idempotently on every playbook execution.

### RAG Stack

The **Qdrant** vector database (port 6333) stores embeddings, while **raphael-rag** (port 8002) provides the retrieval-augmented generation API. Together they form the knowledge-retrieval backend that feeds context into inference workflows.

---

## Deployment & Wiring

### Baseline Setup (`setup-agx-orin.yml`)

The Ansible playbook `setup-agx-orin.yml` provisions the node from scratch:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
2. **Network configuration** — Ethernet interface `eno1` set to DHCP via NetworkManager (`Wired connection 1`), reserved through Pi-hole DHCP.
3. **System updates** — apt cache refresh and safe upgrades.
4. **Baseline packages** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
5. **CUDA environment** — `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
6. **Power mode** — `nvpmodel -m 0` (MAXN) set immediately.
7. **Clock locking** — a dedicated `jetson-clocks.service` systemd unit runs `jetson_clocks` on every boot (`Type=oneshot`, `RemainAfterExit=yes`, `WantedBy=multi-user.target`).
8. **[Docker](/glossary#docker)** — ensured started and enabled.

### Architect Tuning (`tune-agx-architect.yml`)

This playbook deploys the production `llama-server.service` unit file to `/etc/systemd/system/llama-server.service` with the full Architect configuration (model path, context size, bind address). It also re-applies MAXN power mode and clock locks before deploying the unit.

### systemd Units

| Unit | Purpose | Type |
|---|---|---|
| `jetson-clocks.service` | Lock clocks at boot | oneshot |
| `llama-server.service` | CUDA inference server | long-running |
| `qdrant.service` | Vector database | long-running |
| `raphael-rag.service` | RAG API server | long-running |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line designation for high-performance embedded Jetson modules. |
| **ARM64 / aarch64** | A 64-bit processor architecture; the Jetson AGX Orin uses this instead of x86. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically on a network. |
| **Docker** | A platform for running applications in isolated containers. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp. |
| **GPU** | Graphics Processing Unit — a processor optimized for parallel math workloads. |
| **MAXN** | The maximum-performance power mode on Jetson devices (`nvpmodel -m 0`). |
| **nvgpu** | NVIDIA's kernel-mode GPU driver, referenced as the accelerator type. |
| **Pi-hole** | A network-level ad blocker that also acts as a DHCP server. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an LLM's context to improve accuracy. |
| **SoC** | System on a

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:06 PM EST.*
