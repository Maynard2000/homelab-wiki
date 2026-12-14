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
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned on-demand but not yet provisioned.

### Loaded Model

The `llama-server` instance runs:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter Mixture-of-Experts model quantised to IQ4_XS, split across two GGUF shards. It serves a **65 536-token context window**, enabling deep multi-step reasoning and long-document analysis.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook locks the Jetson to maximum performance:

- **`nvpmodel -m 0`** — sets MAXN power mode (all CPU/GPU cores active at max frequency).
- **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum supported frequencies, eliminating dynamic frequency scaling.

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clocks are re-locked on every boot after `multi-user.target`.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via `nmcli` with DHCP reservation for Pi-hole
- CUDA environment variables exported in `/etc/profile.d/cuda.sh`
- Build toolchain installed (cmake, build-essential, python3-venv)
- Docker service enabled and started

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP/gRPC |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

### Systemd Units

**llama-server.service** (deployed by `tune-agx-architect.yml`):

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target

[Service]
ExecStart=/opt/llama.cpp/build/bin/llama-server \
  --model /opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf \
  --host 0.0.0.0 --port 8080 --ctx-size 65536
```

Key variables from the playbook:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `ctx_size` | `65536` |

**jetson-clocks.service** (deployed by `setup-agx-orin.yml`):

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

### Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, networking, CUDA, Docker |
| `tune-agx-architect.yml` | Power mode, clock lock, llama-server unit |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation).

### Connectivity Notes

- SSH access uses the standard port defined in `inventory.json` (variable `${INVENTORY.agx-orin.ssh_port}`).
- The node is currently **unreachable** at discovery time (`registered: false`, `detected: unreachable`), so live health checks will fail until it is powered on and network-connected.
- Once online, all three services (qdrant, raphael-rag, llama-server) should be in `running` state per the defined intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimised for AI/math workloads |
| **nvgpu** | NVIDIA GPU kernel driver module on Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents into an LLM prompt to ground answers in real data |
| **GGUF** | File format used by llama.cpp to store quantised model weights |
| **IQ4_XS** | A 4-bit quantisation scheme (importance-matrix quantised, extra-small) that reduces model size with minimal quality loss |
| **MoE** | Mixture of Experts — model architecture where only a subset of parameters activates per token, giving large capacity at lower compute cost |
| **ctx-size** | Context size — maximum number of

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:56 PM EST.*
