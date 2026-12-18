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

Three services are defined and enabled on the node:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port/unit TBD via inventory variables).

### Inference Model

The `llama-server` service loads:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a two-shard GGUF model stored at `/opt/models/UD-IQ4_XS/`. The server binary lives at `/opt/llama.cpp/build/bin/llama-server` and binds to `0.0.0.0:8080` with a context window of **65,536 tokens**.

### Power & Clock Configuration

The node runs at **MAXN power mode** (mode 0 via `nvpmodel`) with clocks locked to maximum via `jetson_clocks`. A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures clocks are re-locked on every boot after `multi-user.target`.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA paths, power mode |
| `tune-agx-architect.yml` | Deploy llama-server unit for Architect role |

**`setup-agx-orin.yml`** performs:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via `nmcli` for DHCP reservation (Pi-hole)
- APT cache update + safe upgrades
- Installs: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- CUDA environment variables in `/etc/profile.d/cuda.sh`
- Sets `nvpmodel -m 0` (MAXN) and creates `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** performs:

- Re-applies MAXN power mode and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit with full CUDA inference configuration for the Qwen4-35B Architect role

### systemd Unit: llama-server

The deployed unit file (`/etc/systemd/system/llama-server.service`) is configured as:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target

[Service]
ExecStart=/opt/llama.cpp/build/bin/llama-server \
  --model /opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf \
  --host 0.0.0.0 --port 8080 --ctx-size 65536

[Install]
WantedBy=multi-user.target
```

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

### Network

The node uses interface `eno1` with DHCP (connection name: "Wired connection 1"), managed by NetworkManager. A Pi-hole DHCP reservation ensures a stable IP assignment.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; lower power than x86 but increasingly capable |
| **CUDA** | NVIDIA's parallel computing platform and GPU programming model |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically |
| **GGUF** | A file format for storing quantized language models used by llama.cpp |
| **GPU** | Graphics Processing Unit — massively parallel processor ideal for ML inference |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) reducing model size with minimal quality loss |
| **LLM** | Large Language Model — AI model trained on vast text for generation/reasoning |
| **MAXN** | Maximum Performance power mode on Jetson devices (all cores at full clock) |
| **nGPU** | NVIDIA GPU kernel driver on Tegra/SoC platforms |
| **nmcli** | Command-line tool for controlling NetworkManager connections |
| **nvpmodel** | NVIDIA utility to set power/thermal profiles on Jetson boards |
| **Pi-hole** | Network-level ad blocker that also acts as a DNS/DHCP server |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with external knowledge retrieval |
| **SoC** | System on Chip — all components (CPU, GPU, memory controller) on one package |
| **systemd** | Init system and service manager for Linux; manages unit files |
| **UD** | "Unsloth Dynamic" — a fine-tuning/quantization method by Unsloth AI |
| **x86_64** | Standard 64-bit PC architecture (Intel/AMD), contrasted with ARM64 |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:50 AM EST.*
