# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](#learning-corner)** pipeline — **Qdrant** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

Three systemd services are defined and enabled on the node:

| Service | Port | Unit file | State |
|---|---|---|---|
| Qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port/unit TBD in inventory).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter model in UD-IQ4_XS quantization split across two GGUF shards. The model file lives at:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binary is built from source at `/opt/llama.cpp/build/bin/llama-server` and binds to `0.0.0.0:8080` with a **65,536-token context window**, tuned for deep architectural reasoning rather than fast code completion.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at maximum frequency).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, eliminating dynamic scaling jitter during inference.

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clock locking persists across reboots.

### Network Configuration

The baseline setup playbook (`setup-agx-orin.yml`) configures:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
- **Ethernet** (`eno1`, "Wired connection 1") set to DHCP via NetworkManager (`nmcli`), relying on a Pi-hole DHCP reservation for a stable IP.
- **CUDA environment** exported in `/etc/profile.d/cuda.sh` — adds `/usr/local/cuda/bin` to `PATH` and `/usr/local/cuda/lib64` to `LD_LIBRARY_PATH`.
- **Baseline packages**: curl, git, htop, tmux, cmake, build-essential, python3-venv.
- **Docker** started and enabled.

---

## Deployment & Wiring

### Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | Deploy llama-server unit, lock clocks |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation).

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### systemd Unit: llama-server

The `tune-agx-architect.yml` playbook deploys the following unit to `/etc/systemd/system/llama-server.service`:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target

[Service]
# Runs as user maynard, invokes llama-server with model + context flags
```

Key variables from the playbook:

- `service_user`: `maynard`
- `llama_bin`: `/opt/llama.cpp/build/bin/llama-server`
- `model_path`: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- `bind_host`: `0.0.0.0`
- `bind_port`: `8080`
- `ctx_size`: `65536`

### Drift & Recovery

Since `profile_infra.yaml` reports the node as **unreachable** (`detected: []` for roles and services), any configuration changes must be validated once connectivity is restored. The defined state in the profile is authoritative — if the node comes back online with different services or roles, the profile should be updated to reflect reality or the node should be brought back in line with intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector database before answering, grounding responses in real data. |
| **GGUF** | A binary file format for storing quantized language models, designed for efficient loading in llama.cpp. |
| **UD-IQ4_XS** | A specific quantization scheme (Ultra-Dense 4-bit Extra Small) that compresses model weights to ~4 bits per parameter, drastically reducing memory usage with modest quality loss. |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface on Jetson platforms, exposing GPU compute to userspace. |
| **MAXN** | NVIDIA Jetson's maximum-performance power mode (mode 0), activating all CPU/GPU cores at full clock. |
| **jetson_clocks** | A Jetson utility that locks CPU, GPU, and EMC (external memory controller) frequencies to their maximum, preventing thermal throttling or dynamic downclocking. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:03 PM EST.*
