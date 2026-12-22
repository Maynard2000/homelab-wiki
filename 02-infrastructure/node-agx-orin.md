# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves the homelab as the **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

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

The **llama-server** is the inference engine. It serves the model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` from `/opt/models/UD-IQ4_XS/`. The binary lives at `/opt/llama.cpp/build/bin/llama-server`, binds to `0.0.0.0:8080`, and runs with a **65,536-token context window** under the `maynard` service user.

**Qdrant** provides the vector database on port 6333, and **raphael-rag** exposes the retrieval-augmented generation API on port 8002. Together they form the knowledge-retrieval backend that feeds context into inference requests.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson power mode to **MAXN** (maximum performance, all CPU/GPU cores active).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking during inference.

These commands run both at boot (via a dedicated `jetson-clocks.service` oneshot unit) and are re-applied whenever the architect tuning playbook executes.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- **Passwordless sudo** for the `maynard` user via `/etc/sudoers.d/maynard`.
- **Ethernet** configured on `eno1` with DHCP (connection name "Wired connection 1"), intended for Pi-hole DHCP reservation.
- **CUDA environment** exported via `/etc/profile.d/cuda.sh`, adding `/usr/local/cuda/bin` to `PATH` and `/usr/local/cuda/lib64` to `LD_LIBRARY_PATH`.
- **Baseline packages** installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
- **Docker** started and enabled as a service.

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector DB) | HTTP |

### Systemd Units

| Unit | Purpose |
|---|---|
| `llama-server.service` | CUDA inference server for Qwen4-35B |
| `qdrant.service` | Vector database engine |
| `raphael-rag.service` | RAG API layer |
| `jetson-clocks.service` | Oneshot: lock clocks at boot |

The `llama-server.service` unit is deployed by the `tune-agx-architect.yml` playbook. It is described as "llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)", ordered `After=network.target`, and configured with the model path, bind address, port, and context size as Ansible variables.

### Ansible Playbooks

| Playbook | Role |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, packages, CUDA, power) |
| `tune-agx-architect.yml` | Inference tuning (power mode, llama-server unit) |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation). The tune playbook sets `service_user: "maynard"` and references the GGUF model path and binary location as top-level variables, making it straightforward to swap models or adjust context size.

### Drift Detection

The `profile_infra.yaml` infrastructure profile tracks three states for every service: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned, excluded from drift calculations). Currently all three services match between defined and detected states, and the node reports `drift: none`. A future `vision-model` service is declared with `state: on-demand` but is excluded from drift scoring.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **ARM64 / aarch64** | A processor architecture using 64-bit RISC instructions, common in mobile/embedded devices and servers like the Jetson. |
| **CUDA** | NVIDIA's parallel computing platform and API. Lets software use the GPU for general-purpose computation, not just graphics. |
| **Docker** | A platform for running applications in lightweight, isolated containers. |
| **GGUF** | A file format for storing large language models optimized for use with llama.cpp. |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface, used on Jetson devices. |
| **Pi-hole** | A network-level ad blocker that acts as a DNS server. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a knowledge base before answering, improving accuracy. |
| **SoC** | System on a Chip — all computing components (CPU, GPU, memory controller) integrated onto a single chip. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:32 PM EST.*
