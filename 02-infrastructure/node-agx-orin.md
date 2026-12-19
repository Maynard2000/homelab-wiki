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

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split into two GGUF shards. The model path is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binds to `0.0.0.0:8080` with a **65,536-token context window**, making it suitable for long-form reasoning and multi-step strategic tasks.

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0) with clocks locked via `jetson_clocks`. A dedicated `jetson-clocks.service` ensures maximum performance is applied at every boot:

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

CUDA paths are configured system-wide via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Configuration**

This playbook performs initial node provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up `Wired connection 1` (interface `eno1`) via `nmcli` for DHCP reservation with Pi-hole
- Applies safe apt upgrades and installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment paths
- Sets power mode to MAXN and creates the `jetson-clocks.service`
- Ensures Docker is started and enabled

**2. `tune-agx-architect.yml` — Inference Tuning**

This playbook configures `llama-server` for the Architect role:

- Runs `nvpmodel -m 0` and `jetson_clocks` for maximum performance
- Deploys the `llama-server.service` systemd unit with the Qwen4-35B model, 65536 context, and `0.0.0.0:8080` binding
- Service user: `maynard`
- Binary path: `/opt/llama.cpp/build/bin/llama-server`

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant vector store | HTTP |
| 8002 | raphael-rag API | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Network Configuration

The Ethernet interface `eno1` is managed via NetworkManager (`nmcli`) under the connection name `Wired connection 1`. It uses DHCP (method4: auto) with no static IP, gateway, or DNS overrides — relying on Pi-hole DHCP reservation for consistent addressing.

### Drift & Recovery

When the node is unreachable, `profile_infra.yaml` records `detected: []` for both roles and services, while `defined` entries remain intact. The defined state is authoritative — once the node comes back online, discovery will re-populate detected state and drift should resolve to `none`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an LLM prompt to ground responses in factual data |
| **GGUF** | GPT-Generated Unified Format — a binary file format for storing quantized LLM weights, used by llama.cpp |
| **UD-IQ4_XS** | A specific quantization scheme (4-bit importance-weighted) that reduces model size while preserving quality |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single board |
| **nvgpu** | NVIDIA GPU driver interface on Tegra/Jetson platforms |
| **MAXN** | Maximum Performance power mode on Jetson devices (mode 0), unlocking all CPU/GPU cores at full clock |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to their maximum frequencies for consistent performance |
| **nvpmodel** | NVIDIA command-line tool for switching Jetson power modes |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **nmcli** | NetworkManager command-line interface for managing network connections on Linux |
| **systemd** | The default init system and service manager on most modern Linux distributions |
| **Drift** | A mismatch between defined (desired) state and detected (actual) state in infrastructure-as-code |
| **Tier-1 / Tier-2** | Homelab inference hierarchy — tier-1 handles fast, small-model tasks; tier-2 handles deep, large-model reasoning |
| **Context window

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:28 AM EST.*
