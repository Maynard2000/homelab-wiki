# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — Qdrant vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

---

## Configuration & Components

### Services

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format. The model is split across two GGUF shards:

- `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf`

Model path on disk: `/opt/models/UD-IQ4_XS/`. The server binds to `0.0.0.0:8080` with a **65,536-token context window**, making it suitable for deep multi-step reasoning and long-document analysis.

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0) with locked clocks via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`, ensuring maximum CPU/GPU clocks from boot.
2. **Ansible playbook** (`tune-agx-architect.yml`) — re-applies `nvpmodel -m 0` and `jetson_clocks` whenever the architect tuning playbook runs, guaranteeing consistent performance.

### CUDA Environment

CUDA paths are configured system-wide via `/etc/profile.d/cuda.sh`:

```
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

This ensures all users and services can locate CUDA binaries and shared libraries without per-service configuration.

---

## Deployment & Wiring

### Network Configuration

The node's Ethernet interface (`eno1`) is managed via NetworkManager under the connection name **"Wired connection 1"**. It uses DHCP (`method4: auto`) with a Pi-hole DHCP reservation ensuring a stable IP assignment. The baseline playbook reloads the connection if any network settings change.

### Baseline Setup Playbook

The `setup-agx-orin.yml` Ansible playbook performs initial provisioning:

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for user `maynard` |
| Network | DHCP on `eno1` via nmcli |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot, boot) |
| Docker | Started and enabled |

### Architect Tuning Playbook

The `tune-agx-architect.yml` playbook deploys the production `llama-server.service` systemd unit with the following key parameters:

| Parameter | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

The playbook also re-applies MAXN power mode and locked clocks before deploying the unit file to `/etc/systemd/system/llama-server.service`.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector DB (RAG store) |
| 8002 | raphael-rag | RAG API server |
| 8080 | llama-server | LLM inference (CUDA) |

### Drift & Recovery

Currently `profile_infra.yaml` shows the node as **unreachable** with no detected services or roles. When the node comes back online, discovery should re-populate the `detected` fields. The defined intent (three services, two roles) remains the authoritative target. If drift persists after recovery, verify SSH connectivity and that all three systemd units are enabled.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules (Advanced GPU eXperience). |
| **ARM64 / aarch64** | A 64-bit processor architecture originally designed by ARM Holdings; common in mobile devices, embedded systems, and NVIDIA Jetson boards. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **DHCP** | Dynamic Host Configuration Protocol — network protocol that automatically assigns IP addresses to devices on a network. |
| **GGUF** | GPT-Generated Unified Format — a binary file format for storing large language models, optimized for use with llama.cpp. |
| **GPU** | Graphics Processing Unit — a specialized electronic circuit designed to rapidly manipulate memory to accelerate matrix/vector math, widely used for AI inference. |
| **nmcli** | NetworkManager Command Line Interface — a tool

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:24 AM EST.*
