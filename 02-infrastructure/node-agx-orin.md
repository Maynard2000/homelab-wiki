# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG pipeline** (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

### Services & Ports

Three services are defined and enabled on `agx-orin`:

| Service | Port | Systemd Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned on-demand (port and unit TBD in inventory).

### Loaded Model

The `llama-server` instance serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a **35-billion-parameter Mixture-of-Experts** model (Qwen4-35B-A3B) quantised to IQ4_XS format, split across two GGUF shards. The model is stored at `/opt/models/UD-IQ4_XS/` and served via llama.cpp's CUDA backend.

### Power & Clock Configuration

The node runs at **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clock locking persists across reboots.

### Network Configuration

The Ethernet interface `eno1` is configured via NetworkManager (`nmcli`) with DHCP (method4: auto). The connection is named **"Wired connection 1"** and is set up to receive a static reservation from Pi-hole's DHCP server, giving the node a stable IP for service discovery.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for user `maynard` |
| Network | DHCP on `eno1` via nmcli |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power | `nvpmodel -m 0` + `jetson_clocks` on boot |
| Docker | Service started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook deploys the production `llama-server` systemd unit with the following parameters:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying the unit, ensuring the hardware is at peak performance when inference starts.

### Systemd Unit: `llama-server.service`

The deployed unit file:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target

[Service]
# Runs as maynard, binds 0.0.0.0:8080, 65536 ctx
```

The unit starts after network is available, ensuring the RAG pipeline and any upstream callers can reach the inference endpoint immediately on boot.

### Service Discovery & Drift

The `profile_infra.yaml` file tracks three states per service:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

Currently, `agx-orin` is **unreachable** at discovery time (`detected: unreachable`), so all detected arrays are empty. The defined intent (all three services enabled) remains the source of truth until the node comes back online.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — a complete computer (CPU, GPU, memory controller, I/O) on a single chip |
| **nvgpu** | NVIDIA GPU driver/kernel module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before answering, improving factual accuracy |
| **GGUF** | A binary file format for storing llama.cpp models; supports quantisation and memory-mapped loading |
| **IQ4_XS** | A quantisation scheme (importance-weighted 4-bit, extra-small) that compresses model weights while preserving quality |
| **MoE** | Mixture of Experts — an architecture where only a subset of "expert" sub-networks activate per token, giving large capacity at lower compute cost |
| **ctx_size** | Context size — the maximum number of tokens (words/fragments) the model can "see" in a single prompt |
| **MAXN** | Maximum Performance — the highest

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:30 AM EST.*
