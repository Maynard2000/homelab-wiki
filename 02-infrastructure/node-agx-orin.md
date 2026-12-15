# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/glossary#rag)** pipeline (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### Loaded Model

The `llama-server` instance serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter Mixture-of-Experts model (Qwen4-35B-A3B) quantised to IQ4_XS format, split across two GGUF shards. It runs at a **65 536-token context window**, bound to `0.0.0.0:8080`.

### Power & Clock Configuration

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated `jetson-clocks.service` systemd unit ensures clocks are re-applied on every boot:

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

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Repo | Purpose |
|---|---|---|
| `setup-agx-orin.yml` | lab-runner | Baseline OS config |
| `tune-agx-architect.yml` | lab-runner | LLM tuning & systemd |

**`setup-agx-orin.yml`** performs initial provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up `Wired connection 1` (interface `eno1`) via NetworkManager for Pi-hole DHCP reservation
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Applies CUDA environment profile
- Sets MAXN power mode and creates the `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** deploys the inference stack:

- Locks power mode and clocks (idempotent)
- Writes the `llama-server.service` systemd unit targeting `/opt/llama.cpp/build/bin/llama-server`
- Binds to `0.0.0.0:8080` with `--ctx-size 65536`
- Model path: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- Service user: `maynard`

### Network & Ports

| Port | Service | Protocol |
|---|---|---|
| 22 | SSH | TCP |
| 6333 | Qdrant | HTTP/gRPC |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

The node connects via Ethernet on `eno1` with DHCP managed by Pi-hole. SSH port and IP are resolved from the inventory (`${INVENTORY.agx-orin.ip}`, `${INVENTORY.agx-orin.ssh_port}`).

### Drift & Registration

The node is currently marked `registered: false` in `profile_infra.yaml`, meaning it has not been formally onboarded into the discovery pipeline. Its detected state is `unreachable`, so no live role or service detection has occurred. The defined intent (all three services enabled, two active roles) is authoritative until the node comes back online and is re-registered.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **SoC** | System on a Chip — a complete computer integrated into a single chip |
| **GPU** | Graphics Processing Unit — parallel processor used for AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module on Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — pattern where an LLM queries a vector store for context before answering |
| **LLM** | Large Language Model — neural network that generates text |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format |
| **IQ4_XS** | Importance-aware 4-bit extra-small quantisation — compresses model weights to ~4 bits each |
| **MoE** | Mixture of Experts — architecture where only a subset of parameters activates per token (A3B = 3B active) |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's GPU computing platform and API |
| **systemd** | Linux init system and service manager |
| **Docker** | Container runtime for packaging applications in isolated environments |
| **aarch64** | 64-bit ARM architecture (also called ARMv8-A or ARM64) |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically |
| **Pi-hole**

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:45 AM EST.*
