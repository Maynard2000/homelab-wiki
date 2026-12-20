# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — **Qdrant** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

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

---

## Configuration & Components

### Services

Three systemd services are defined and enabled on `agx-orin`:

| Service | Port | Unit File | State |
|---|---|---|---|
| Qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port/unit TBD).

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to 4-bit using the UD-IQ4_XS method. The model is split across two GGUF shards:

- `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf`

Model path on disk: `/opt/models/UD-IQ4_XS/`. The server binary lives at `/opt/llama.cpp/build/bin/llama-server` and binds to `0.0.0.0:8080` with a **65,536-token context window**.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at maximum frequency).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking during inference.

These are applied both at boot (via a dedicated `jetson-clocks.service` oneshot unit) and re-asserted whenever the tuning playbook runs.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS configuration |
| `tune-agx-architect.yml` | Inference tuning & llama-server deploy |

**`setup-agx-orin.yml`** performs initial provisioning:

1. Configures passwordless sudo for the `maynard` user.
2. Sets up the `eno1` ethernet interface ("Wired connection 1") via `nmcli` for DHCP reservation through Pi-hole.
3. Updates apt cache and applies safe upgrades.
4. Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
5. Configures CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) in `/etc/profile.d/cuda.sh`.
6. Sets Jetson power mode to MAXN and creates a `jetson-clocks.service` to lock clocks at boot.
7. Ensures Docker is started and enabled.

**`tune-agx-architect.yml`** deploys the inference stack:

1. Re-asserts MAXN power mode and locked clocks.
2. Writes the `llama-server.service` systemd unit to `/etc/systemd/system/`, configured for the Qwen4-35B Architect role with CUDA acceleration, 65K context, and bind on `0.0.0.0:8080`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | boot |
| `raphael-rag.service` | long-running | boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

### Drift & Reconciliation

The node is currently **unregistered** (`registered: false`) and **unreachable** at discovery time. All three services show `detected: []` despite being defined as enabled. Once the node comes back online, a discovery pass should reconcile detected state against defined intent. The `loaded_models` field confirms the expected model (`Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`) on port 8080 when reachable.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules (Advanced GPU eXperience). |
| **ARM64 / aarch64** | A 64-bit processor architecture originally designed for mobile/embedded devices; the Jetson uses this instead of x86. |
| **CUDA** | NVIDIA's parallel computing platform and API — lets software tap into the GPU for general-purpose work like AI inference. |
| **GGUF** | A file format for storing large language models optimized for the llama.cpp inference framework. |
| **UD-IQ4_XS** | A specific quantization scheme (Ultra-Dense 4-bit, Extra Small) that compresses model weights to ~4 bits per parameter, drastically reducing memory usage with modest quality loss. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before answering, grounding responses in real data. |
| **Qdrant** | An open-source vector database optimized for fast

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:35 PM EST.*
