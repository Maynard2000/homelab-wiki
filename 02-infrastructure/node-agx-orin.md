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

| Service | Port | Unit | Purpose |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API backend |
| qdrant | 6333 | `qdrant.service` | Vector database |

A future **vision-model** service is planned on-demand but not yet provisioned.

### Loaded Model

The `llama-server` instance runs:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a **35-billion-parameter Mixture-of-Experts** model (Qwen4-35B-A3B) quantised to **IQ4_XS** format, split across two GGUF shards. It is served at **65 536 tokens** of context — the largest context window in the homelab — enabling deep multi-step reasoning and long-document analysis.

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to **MAXN** (mode 0), unlocking all CPU and GPU cores at full clock.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking survives reboots:

```ini
[Unit]
Description=Lock Jetson AGX Orin clocks to maximum performance
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/usr/bin/jetson_clocks
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

### CUDA Environment

CUDA paths are configured globally via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

This ensures all users and services can locate CUDA binaries and shared libraries without per-user configuration.

---

## Deployment & Wiring

### Network Configuration

The node uses **Wired connection 1** on interface `eno1` with DHCP (method4: auto). A **Pi-hole DHCP reservation** ensures a stable IP address assignment. The connection is managed via `nmcli` (NetworkManager CLI).

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The initial provisioning playbook performs:

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | nmcli DHCP on `eno1`, Pi-hole reservation |
| System updates | `apt upgrade: safe`, cache refresh |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA paths | `/etc/profile.d/cuda.sh` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` systemd unit |
| Docker | Started and enabled |

### Architect Tuning Playbook (`tune-agx-architect.yml`)

This playbook reconfigures `llama-server` specifically for the **Architect** (tier-2 deep strategist) role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind address | `0.0.0.0:8080` |
| Context size | `65536` |

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` to guarantee maximum performance before deploying the updated systemd unit.

### Port Summary

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents (retrieved from a vector store) into an LLM's context to ground its responses in factual data. |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp to store quantised model weights in a single (or sharded) file. |
| **IQ4_XS** | A quantisation scheme in llama.cpp that compresses model weights to ~4-bit integers with extra-small block sizes, reducing memory usage at minimal quality loss. |
| **MoE** | Mixture-of-Experts — an architecture where only a subset of model parameters ("experts") are activated per token, allowing large total parameter counts with lower per-token compute. |
| **MAXN** | NVIDIA's maximum-performance power mode on Jetson devices, unlocking all CPU/GPU cores at full clock speed. |
| **nvpmodel** | NVIDIA's command-line tool for switching Jetson power modes (e.g., mode 0 = MAXN). |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and EMC (external memory controller) clocks to their maximum frequencies. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:34 PM EST.*
