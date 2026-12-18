# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

Three services are defined and enabled on the node:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a two-part quantized GGUF model stored at `/opt/models/UD-IQ4_XS/`. The IQ4_XS quantization balances quality and memory footprint for the Jetson's unified memory architecture.

### Power & Clock Configuration

The node runs at **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the power mode to MAXN (mode 0), unlocking all CPU and GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | Ethernet `eno1` via `nmcli`, DHCP reservation through Pi-hole |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets `PATH` and `LD_LIBRARY_PATH` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) |
| Docker | Started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook configures `llama-server` specifically for the Architect (tier-2 deep reasoning) role:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

The playbook first ensures MAXN power mode and locked clocks, then deploys the systemd unit file to `/etc/systemd/system/llama-server.service`.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (OpenAI-compat) |

### Systemd Unit: `llama-server.service`

Deployed by `tune-agx-architect.yml`:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target
```

The unit runs as user `maynard`, binds to all interfaces on port 8080, and loads the Qwen4-35B model with 65,536-token context.

### Systemd Unit: `jetson-clocks.service`

Deployed by `setup-agx-orin.yml`:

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

### Connectivity Notes

- SSH access via the node's registered IP and SSH port (from inventory).
- The node is currently **unreachable** at discovery time (`drift: present`), meaning services may not be running despite being defined as enabled.
- All three services bind to `0.0.0.0`, making them accessible from other homelab nodes on the local network.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line designation for high-performance Jetson embedded modules |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; lower power than x86 but increasingly competitive for inference |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **Docker** | Container runtime that packages applications with dependencies into portable images |
| **GGUF** | File format for llama.cpp models; stores quantized weights and metadata in a single file |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that reduces model size while preserving quality |
| **LLM** | Large Language Model — a neural network trained on text for generation and reasoning |
| **MAXN** | NVIDIA Jetson power mode 0; maximum performance with all cores and clocks unlocked |
| **nvgpu** | NVIDIA's kernel-mode GPU driver for Tegra/SoC platforms |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:08 AM EST.*
