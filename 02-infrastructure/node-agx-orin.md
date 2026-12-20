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

### Model Configuration

The `llama-server` instance is tuned for the **Architect** role via the `tune-agx-architect.yml` playbook:

| Parameter | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

The model is a two-shard GGUF split; the first shard (`00001-of-00002`) is referenced in the systemd unit. The server binds to all interfaces on port 8080, making it reachable from other homelab nodes.

### Power & Clock Management

The node is locked to **maximum performance** through two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) applies `jetson_clocks` at every boot after `multi-user.target`. The `tune-agx-architect.yml` playbook also re-applies both commands before deploying the inference unit, ensuring clocks are locked even after manual intervention.

---

## Deployment & Wiring

### Baseline Setup (`setup-agx-orin.yml`)

The Ansible playbook `setup-agx-orin.yml` performs initial provisioning:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
2. **Network configuration** — Ethernet interface `eno1` set to DHCP via NetworkManager (`Wired connection 1`), intended for Pi-hole DHCP reservation.
3. **Package installation** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
4. **CUDA environment** — `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
5. **Power mode** — `nvpmodel -m 0` applied immediately.
6. **Clock lock service** — `jetson-clocks.service` created and enabled.
7. **Docker** — started and enabled.

### Architect Tuning (`tune-agx-architect.yml`)

The `tune-agx-architect.yml` playbook reconfigures `llama-server` for the deep-reasoning role:

1. Re-applies `nvpmodel -m 0` and `jetson_clocks` (idempotent).
2. Deploys a new `/etc/systemd/system/llama-server.service` unit file configured for the Qwen4-35B-A3B model with 65,536-token context, bound to `0.0.0.0:8080`.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | Qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (Qwen4-35B) |

### Drift & Reconciliation

Current drift is **present**: the node is unreachable at discovery time, so all `detected` fields are empty. Once the node comes back online, a discovery run should confirm all three services are running and the correct model is loaded. The `tune-agx-architect.yml` playbook can be re-run to reassert the desired configuration if needed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules (Advanced GPU eXplorer). |
| **ARM64 / aarch64** | A 64-bit processor architecture originally from ARM Holdings; the standard for mobile and embedded SoCs, including Jetson. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose workloads. |
| **Docker** | A containerization platform that packages applications into portable, isolated containers. |
| **GGUF** | A binary file format for storing large language models, optimized for use with llama.cpp. |
| **GPU** | Graphics Processing Unit — a specialized processor designed for parallel math, now widely used for AI inference. |
| **IQ4_XS** | A quantization scheme (importance-weighted 4-bit extra-small) that compresses model weights to reduce memory usage with minimal quality loss. |
| **LLM** | Large Language Model — a neural network trained on text that can generate, reason about, and summarize language. |
| **nGPU** | NVIDIA GPU — the kernel-level driver interface for NVIDIA graphics hardware on Linux. |
| **nvpmodel** | NVIDIA's command-line tool for setting power/clock profiles on Jetson devices. |
| **Pi

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:17 AM EST.*
