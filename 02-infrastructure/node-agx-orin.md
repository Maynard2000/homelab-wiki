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

A future **vision-model** service is planned (on-demand state), with port and unit file still templated in the inventory.

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter model quantized to UD-IQ4_XS format, split across two GGUF shards. The model file resides at:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binds to `0.0.0.0:8080` with a **65,536-token context window**, making it suitable for long-context reasoning tasks that require holding large amounts of code or documentation in working memory.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU cores and GPU clocks unlocked).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks at their maximum supported frequencies, preventing dynamic downclocking during inference.

These commands run both at boot (via a dedicated `jetson-clocks.service` oneshot unit) and during playbook execution.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node configuration:

- Configures passwordless sudo for the `maynard` user.
- Sets up the `eno1` Ethernet interface ("Wired connection 1") via `nmcli` for DHCP reservation through Pi-hole.
- Updates apt cache and applies safe upgrades.
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
- Configures CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) in `/etc/profile.d/cuda.sh`.
- Sets Jetson power mode to MAXN and creates a `jetson-clocks.service` to lock clocks on every boot.
- Ensures Docker is started and enabled.

**2. `tune-agx-architect.yml` — Inference Tuning**

This playbook deploys the production `llama-server` systemd unit configured for the Architect role:

- Runs `nvpmodel -m 0` and `jetson_clocks` for max performance.
- Writes `/etc/systemd/system/llama-server.service` with the full inference configuration (model path, context size, bind address).
- The service unit description reads: *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"*.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (inference) | HTTP |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector database |
| `raphael-rag.service` | long-running | RAG API backend |
| `jetson-clocks.service` | oneshot | Lock clocks at boot |

### Drift & Reachability

The node is currently **unregistered** (`registered: false`) and **unreachable** during discovery scans. All three services show `detected: []` — no live state is observed. The `defined` state remains the source of truth. Once the node comes back online, discovery should reconcile detected services against the defined intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **GGUF** | GPT-Generated Unified Format — a binary file format for storing quantized LLM weights, used by llama.cpp. |
| **GPU** | Graphics Processing Unit — a parallel processor originally for graphics, now widely used for ML inference acceleration. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents (retrieved from a vector store) into an LLM's context to improve factual accuracy. |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single die. |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dynamic 4-bit, Extra Small) that compresses model weights to ~4 bits per parameter, reducing memory usage at a small accuracy cost. |
| **aarch64** | The 64-bit ARM architecture (also called ARMv8-A / ARM64), used by the Jetson AGX Orin. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose computation. |
| **nvgpu** | NVIDIA GPU — the kernel-level GPU driver interface on Jetson platforms. |
| **nvpmodel** | NVIDIA Power Model — a Jetson utility to select predefined power/clock profiles (mode 0 = MAXN, maximum performance). |
| **jet

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:48 PM EST.*
