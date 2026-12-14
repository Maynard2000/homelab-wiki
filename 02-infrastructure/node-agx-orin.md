# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/glossary#rag) pipeline** (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time, so detected roles and services are empty. The defined intent remains authoritative.

---

## Configuration & Components

### Services

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned (on-demand, port/unit TBD via inventory variables).

### Loaded Model

The `llama-server` instance runs **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter Mixture-of-Experts model quantised to IQ4_XS format, split across two GGUF shards. Context window is set to **65 536 tokens**, enabling deep multi-step reasoning.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at maximum frequency).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, eliminating dynamic scaling jitter during inference.

These are applied both at runtime (via the tuning playbook) and at boot (via a dedicated `jetson-clocks.service` oneshot unit).

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from a fresh state:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
2. **Network** — configures `Wired connection 1` on interface `eno1` with DHCP (method4: auto), relying on Pi-hole DHCP reservation for a stable address.
3. **Packages** — installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
4. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
5. **Docker** — ensures the Docker daemon is started and enabled.
6. **Power** — applies MAXN mode and creates the `jetson-clocks.service` boot unit.

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB API) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | enabled at boot |
| `raphael-rag.service` | long-running | enabled at boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

The `llama-server.service` unit is deployed by `tune-agx-architect.yml` and binds to `0.0.0.0:8080`, making the inference API reachable from other homelab nodes. The binary lives at `/opt/llama.cpp/build/bin/llama-server` and the model at `/opt/models/UD-IQ4_XS/`.

### Playbooks

| Playbook | Repo | Purpose |
|---|---|---|
| `setup-agx-orin.yml` | lab-runner | Baseline provisioning |
| `tune-agx-architect.yml` | lab-runner | Power + llama-server config |

### Connectivity

The node is **not registered** in the Ansible inventory (`registered: false`) and is currently **unreachable** at discovery time. SSH access is configured via inventory variables (`ssh_port`, `fqdn`). Once online, the node should be registered and re-discovered to clear drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before answering, grounding responses in real data. |
| **GGUF** | A file format for storing quantised LLM weights, designed for use with llama.cpp. |
| **IQ4_XS** | A quantisation scheme (importance-matrix 4-bit, extra-small) that compresses model weights while preserving quality. |
| **MoE** | Mixture-of-Experts — an architecture where only a subset of model parameters activate per token, giving large capacity at lower compute cost. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **nvpmodel** | NVIDIA's Jetson power-mode utility; mode 0 = MAXN (maximum performance). |
| **jetson_clocks** | A Jetson utility that locks CPU/GPU/EMC clocks to their maximum frequency for deterministic performance. |
| **Drift** | The difference between defined intent (what should be running) and detected reality (what is actually running). |
| **Tier-1 / Tier-2** | Homelab inference hierarchy — tier-1 is the fast, low-latency tactical node; tier-2 is the deep-reasoning strategic node. |
| **aarch64** | The 64-bit ARM architecture, used by the Jetson AGX Orin's CPU. |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks like clock locking). |
| **DHCP

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:08 AM EST.*
