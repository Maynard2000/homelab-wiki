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

A future **vision-model** service is planned (on-demand, port/unit TBD in inventory).

### Loaded Model

The `llama-server` instance on port **8080** serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model file (split across two shards) quantized at IQ4_XS precision, optimized for the Jetson's unified memory architecture.

### Power & Clock Configuration

The node runs at **MAXN** power mode (`nvpmodel -m 0`) with clocks locked to maximum via `jetson_clocks`. A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking persists across reboots:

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
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | llama-server systemd unit + model tuning |

### Baseline Setup (`setup-agx-orin.yml`)

The baseline playbook performs:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Network configuration** — sets "Wired connection 1" on `eno1` to DHCP (auto) for Pi-hole reservation
3. **Package installation** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
4. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
5. **Power mode** — sets MAXN via `nvpmodel -m 0`
6. **Clock locking** — deploys and enables `jetson-clocks.service`
7. **Docker** — ensures Docker daemon is started and enabled

### Architect Tuning (`tune-agx-architect.yml`)

This playbook deploys the production `llama-server` systemd unit with the following parameters:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying the unit file to `/etc/systemd/system/llama-server.service`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Connectivity Notes

- The node is **not registered** in the live inventory (`registered: false`) and is currently **unreachable** at discovery time.
- SSH access uses the standard port defined in `inventory.json` under `INVENTORY.agx-orin.ssh_port`.
- The `llama-server` binds to `0.0.0.0:8080`, making it accessible from other homelab nodes for inference requests.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance embedded Jetson modules |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the instruction set the Jetson uses |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated computation |
| **Docker** | Container runtime that packages applications into portable, isolated containers |
| **GGUF** | A model file format used by llama.cpp for storing quantized language models |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that reduces model size at some quality cost |
| **LLM** | Large Language Model — a neural network trained on text for generation/reasoning |
| **MAXN** | Maximum Performance mode on Jetson; unlocks all CPU/GPU cores at full clock |
| **nvpmodel** | NVIDIA command-line tool to set power/thermal mode on Jetson devices |
| **nvgpu** | NVIDIA's kernel-level GPU driver namespace on Tegra/ARM platforms |
| **Pi-hole** | Network-level ad blocker that also acts as a DHCP server |
| **Qdrant** | An open-source vector similarity search engine used for RAG retrieval |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved knowledge |
| **SoC** | System on a Chip — all computing components integrated onto a single chip |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:48 PM EST.*
