# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

| Service | Port | Systemd Unit |
|---|---|---|
| qdrant | 6333 | `qdrant.service` |
| raphael-rag | 8002 | `raphael-rag.service` |
| llama-server | 8080 | `llama-server.service` |

A future **vision-model** service is planned (on-demand, port TBD).

### LLM Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** from `/opt/models/UD-IQ4_XS/`. The model is served via the `llama.cpp` CUDA inference server binary at `/opt/llama.cpp/build/bin/llama-server`, bound to `0.0.0.0:8080` with a context size of **65 536 tokens**. The service runs under the `maynard` user account.

### Power & Clock Configuration

The node is locked to maximum performance:

- **Power mode:** `nvpmodel -m 0` (MAXN mode) — all CPU and GPU cores at full clock.
- **Clock locking:** `jetson_clocks` applied at boot via a dedicated `jetson-clocks.service` oneshot unit (`After=multi-user.target`, `RemainAfterExit=yes`).
- **CUDA environment:** `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda/bin` and `/usr/local/cuda/lib64`.

### Network Baseline

Ethernet interface `eno1` is configured via NetworkManager (`nmcli`) with DHCP (`method4: auto`) under the connection name **"Wired connection 1"**, reserved through Pi-hole DHCP for a stable address assignment.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for `maynard` via `/etc/sudoers.d/maynard` |
| Network | DHCP on `eno1` ("Wired connection 1") |
| Packages | `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv` |
| CUDA env | `/etc/profile.d/cuda.sh` |
| Power | `nvpmodel -m 0` + `jetson-clocks.service` |
| Docker | Started and enabled |

**2. `tune-agx-architect.yml` — Architect Role Tuning**

| Task | Detail |
|---|---|
| Power lock | `nvpmodel -m 0` + `jetson_clocks` (idempotent) |
| Systemd unit | Deploys `llama-server.service` to `/etc/systemd/system/` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080`, context 65536 |
| Service user | `maynard` |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Drift & Reachability

The node is currently **unreachable** at discovery time (`status.detected: unreachable`). All detected roles and services are empty in `profile_infra.yaml`. The defined intent (three services, two roles) remains the authoritative configuration. Once the node comes back online, a discovery refresh should reconcile detected state against defined state and clear the drift flag.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an LLM prompt to ground responses in real data. |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single board. |
| **nvgpu** | NVIDIA GPU kernel driver module; the Linux interface for CUDA workloads on Jetson. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration. |
| **MAXN** | Maximum Power mode on Jetson (`nvpmodel -m 0`); unlocks all CPU/GPU cores at full clock speed. |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to their maximum frequencies for consistent peak performance. |
| **GGUF** | GPT-Generated Unified Format — the file format used by `llama.cpp` for quantized model weights. |
| **IQ4_XS** | A quantization scheme (importance-matrix 4-bit extra-small) that compresses model weights to reduce memory usage with minimal quality loss. |
| **Qwen4-35B-A3B** | A 35-billion-parameter Qwen4 model with 3B active parameters (Mixture-of-Experts architecture), used here for deep reasoning. |
| **Context size** | The maximum number of tokens (words/subwords) the model can consider in a single prompt + response window. |
| **Drift** | A mismatch between defined (intended) configuration and detected (actual) state on a node. |
| **nmcli** | NetworkManager command-line interface; used to configure network connections on

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:32 AM EST.*
