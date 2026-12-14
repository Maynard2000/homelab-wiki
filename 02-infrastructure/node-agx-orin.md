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

### Services

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned (on-demand, port TBD).

### Loaded Model

The `llama-server` instance runs **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** on port 8080. This is a quantized GGUF model split across two shards, served via llama.cpp with CUDA acceleration.

### Power & Clock Configuration

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated `jetson-clocks.service` ensures clocks are re-applied on every boot:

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

CUDA paths are exported system-wide via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

---

## Deployment & Wiring

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The Ansible playbook performs initial provisioning:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Network config** — Ethernet interface `eno1` set to DHCP ("Wired connection 1") for Pi-hole reservation
3. **Package install** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
4. **CUDA PATH** — profile.d script deployed
5. **Power mode** — `nvpmodel -m 0` (MAXN)
6. **Clock lock service** — `jetson-clocks.service` created and enabled
7. **Docker** — started and enabled

### Architect Tuning Playbook (`tune-agx-architect.yml`)

This playbook reconfigures `llama-server` specifically for the Architect role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65536 |

The playbook also re-applies MAXN power mode and locked clocks before deploying the updated systemd unit.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Connectivity Notes

- SSH access uses the standard port (defined in inventory)
- The node is **not registered** in the IaC inventory (`registered: false`)
- Network relies on DHCP with a Pi-hole reservation for stable addressing
- All services bind to `0.0.0.0`, making them reachable on the local network

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all CPU, GPU, and I/O integrated into one package |
| **GPU** | Graphics Processing Unit — parallel processor used for AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved documents |
| **GGUF** | File format for llama.cpp models (quantized weights + metadata) |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU acceleration |
| **MAXN** | Maximum Performance power mode on Jetson (all cores at full clock) |
| **nvpmodel** | NVIDIA CLI tool to switch Jetson power modes |
| **jetson_clocks** | NVIDIA CLI tool to lock CPU/GPU clocks at maximum frequency |
| **systemd** | Linux init system and service manager |
| **Docker** | Container runtime for packaging apps in isolated environments |
| **Ansible** | Declarative automation tool using YAML playbooks |
| **nmcli** | Command-line tool for NetworkManager (network config) |
| **DHCP** | Dynamic Host Configuration Protocol — automatic IP assignment |
| **Pi-hole** | Network-level ad blocker that also acts as DNS server |
| **Drift** | Mismatch between defined intent and detected reality |
| **Tier-1 / Tier-2** | Inference hierarchy: tier-1 = fast/small model, tier-2 = deep/large model |
| **IQ4_XS** | Extreme 4-bit quantization scheme for GGUF models (smaller, faster) |
| **Context size** | Maximum number of tokens the model can "see" at once (here: 65 53

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:16 AM EST.*
