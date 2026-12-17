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

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures clock locking survives reboots:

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

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS configuration |
| `tune-agx-architect.yml` | Inference tuning & model serving |

#### `setup-agx-orin.yml` — Baseline Configuration

This playbook performs initial provisioning:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** configured on interface `eno1` with DHCP (connection name: "Wired connection 1") for Pi-hole DNS reservation
- **Package installation**: curl, git, htop, tmux, cmake, build-essential, python3-venv
- **CUDA environment**: `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
- **Power mode**: sets MAXN and deploys the `jetson-clocks.service`
- **Docker**: ensures the Docker daemon is started and enabled

#### `tune-agx-architect.yml` — Architect Role Tuning

This playbook configures `llama-server` for the tier-2 deep strategist role:

| Variable | Value |
|---|---|
| `service_user` | maynard |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | 0.0.0.0 |
| `bind_port` | 8080 |
| `ctx_size` | 65536 |

The playbook first locks power/clocks (`nvpmodel -m 0` + `jetson_clocks`), then deploys the systemd unit for `llama-server.service` with the full Architect configuration.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (inference) | HTTP |

### Network & Registration

The node is currently **not registered** (`registered: false`) in the inventory and is **unreachable** at discovery time. Its endpoint details (IP, SSH port, FQDN) are sourced from `inventory.json` via variable interpolation. Once online, it should be reachable on the standard SSH port for Ansible management.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — a complete computer integrated into a single chip (CPU + GPU + memory controller + I/O) |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like neural network inference |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents from a vector store into an LLM prompt to ground responses in factual data |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp for storing quantized model weights |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that reduces model size while preserving reasonable quality |
| **ctx_size** | Context size — the maximum number of tokens (word fragments) the model can consider in a single prompt |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and API for GPU-accelerated computing |
| **MAXN** | Maximum Power Now — the highest performance power mode on Jetson devices (mode 0) |
| **jetson_clocks** | NVIDIA utility that locks all Jetson clocks to maximum frequency for consistent peak performance |
| **nvpmodel** | NVIDIA power model tool — selects between predefined power/performance profiles on Jetson |
| **systemd** | The init system and service manager on Linux; manages startup, dependencies, and lifecycle of daemons

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:27 AM EST.*
