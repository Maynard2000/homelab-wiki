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
| qdrant | 6333 | qdrant.service | enabled |
| raphael-rag | 8002 | raphael-rag.service | enabled |
| llama-server | 8080 | llama-server.service | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter model in UD-IQ4_XS quantization, split across two GGUF shards. The model path on disk is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binary lives at `/opt/llama.cpp/build/bin/llama-server` and binds to `0.0.0.0:8080` with a **65,536-token context window**, making it suitable for long-context reasoning tasks that the tier-1 node's smaller model cannot handle.

### Power & Clock Configuration

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum performance via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`, ensuring clocks are locked on every boot.
2. **Ansible playbook** (`tune-agx-architect.yml`) — re-applies `nvpmodel -m 0` and `jetson_clocks` during tuning runs.

### CUDA Environment

CUDA paths are configured system-wide via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

---

## Deployment & Wiring

### Network Configuration

The node's Ethernet interface (`eno1`) is configured via NetworkManager as **"Wired connection 1"** with DHCP (`method4: auto`). A Pi-hole DHCP reservation ensures a stable IP assignment. The SSH port is managed through the inventory endpoint configuration.

### Ansible Playbooks

Two playbooks manage `agx-orin`:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline: sudo, network, apt, CUDA, power, Docker |
| `tune-agx-architect.yml` | Deploy llama-server unit, lock clocks, set model |

**`setup-agx-orin.yml`** performs initial provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up Ethernet via `nmcli` for DHCP reservation
- Updates apt cache and applies safe upgrades
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment variables
- Sets power mode to MAXN and creates `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** deploys the inference stack:

- Locks clocks via `nvpmodel -m 0` and `jetson_clocks`
- Writes the `llama-server.service` systemd unit to `/etc/systemd/system/`
- Configures the service to run as user `maynard`, binding `0.0.0.0:8080` with 65,536 context size

### systemd Unit: llama-server

The deployed unit file:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target

[Service]
# Runs as maynard, executes llama-server with model and context flags
```

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC (System on Chip) module targeting edge AI and robotics workloads. |
| **aarch64** | 64-bit ARM architecture; the instruction set used by the Jetson's CPU. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically on a network. |
| **Docker** | A platform for running applications in isolated containers. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math workloads. |
| **IQ4_XS** | A quantization scheme (4-bit with extra-small variants) that reduces model size at minimal quality loss. |
| **LLM** | Large Language Model — a neural network trained on text to generate and reason about language. |
| **MAXN** | NVIDIA Jetson's maximum-performance power mode (mode 0), unlocking all CPU/GPU clocks. |
| **nvpmodel** | NVIDIA's command-line tool for switching Jetson power modes. |
| **Pi-hole** | A network-level ad blocker that also acts as a DHCP server. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:19 AM EST.*
