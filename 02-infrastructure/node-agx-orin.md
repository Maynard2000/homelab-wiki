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

| Service | Port | Unit File | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port/unit TBD via inventory variables).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS** — a 35-billion-parameter model quantized to 4-bit using the UD-IQ4_XS scheme, split into two GGUF shards. The first shard (`00001-of-00002`) resides at:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binary lives at `/opt/llama.cpp/build/bin/llama-server` and binds to `0.0.0.0:8080` with a **65,536-token context window**, enabling deep multi-step reasoning across long documents.

### Power & Performance Tuning

The node runs at **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking.

Both are applied at baseline setup and reinforced by a dedicated `jetson-clocks.service` systemd unit that fires on every boot (`After=multi-user.target`, `Type=oneshot`, `RemainAfterExit=yes`).

### Network Configuration

Ethernet interface `eno1` is configured via NetworkManager (`nmcli`) under the connection profile **"Wired connection 1"** with DHCP (`method4: auto`). This allows Pi-hole to assign a consistent IP via DHCP reservation.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA paths, power mode |
| `tune-agx-architect.yml` | Deploy llama-server unit for Architect role |

### Baseline Setup (`setup-agx-orin.yml`)

The baseline playbook performs these tasks in order:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Ethernet DHCP** configuration on `eno1`
3. **apt update + safe upgrades** (cache valid 3600s)
4. **Package install**: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
5. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
6. **Power mode MAXN** — `nvpmodel -m 0`
7. **jetson-clocks.service** — systemd oneshot unit to lock clocks at boot
8. **Docker** — ensure started and enabled

### Architect Tuning (`tune-agx-architect.yml`)

This playbook targets the inference role specifically:

1. **Re-apply MAXN power mode** and `jetson_clocks` (idempotent guard)
2. **Deploy `llama-server.service`** systemd unit with the full model configuration:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target

[Service]
ExecStart=/opt/llama.cpp/build/bin/llama-server \
  --model /opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf \
  --host 0.0.0.0 --port 8080 --ctx-size 65536
```

The service runs as user `maynard` with `become: true` in the playbook.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Drift & Recovery

When `agx-orin` is unreachable, discovery reports `drift: present` and `detected: []` for both roles and services. The defined state in `profile_infra.yaml` remains the source of truth. Once the node comes back online, a discovery refresh should reconcile detected state against defined intent. If services fail to start, re-run `tune-agx-architect.yml` to redeploy the systemd unit and re-lock clocks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **GGUF** | A binary file format for storing quantized large language models, used by llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math workloads |
| **LLM** | Large Language Model — an AI model trained on vast text to generate and reason about language |
| **MAX

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:00 PM EST.*
