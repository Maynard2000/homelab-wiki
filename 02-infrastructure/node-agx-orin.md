# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65,536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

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

### Services & Ports

Three services are defined and enabled on `agx-orin`:

| Service | Port | Systemd Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future on-demand service (`vision-model`) is planned but not yet provisioned.

### LLM Configuration

The `llama-server` runs the **Qwen4-35B-A3B** model quantized to `UD-IQ4_XS` format. Key parameters from the tuning playbook:

| Parameter | Value |
|---|---|
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Context size | 65,536 tokens |
| Bind address | `0.0.0.0:8080` |
| Service user | `maynard` |

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full clock.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) and re-applied by the `tune-agx-architect.yml` playbook before deploying the inference unit.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

**`setup-agx-orin.yml`** — Baseline provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up `Wired connection 1` (interface `eno1`) via `nmcli` for DHCP reservation with Pi-hole
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment (`PATH` + `LD_LIBRARY_PATH`) in `/etc/profile.d/cuda.sh`
- Applies `nvpmodel -m 0` and creates `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** — Inference role tuning:

- Re-applies MAXN power mode and locked clocks
- Deploys the `llama-server.service` systemd unit configured for the Architect role (Qwen4-35B, 65k context, bind `0.0.0.0:8080`)

### Systemd Unit (llama-server)

The deployed unit file at `/etc/systemd/system/llama-server.service`:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target

[Service]
# Runs as user 'maynard', invokes llama-server with model + ctx flags
```

### Network & Connectivity

- **SSH port:** defined in inventory (`${INVENTORY.agx-orin.ssh_port}`)
- **Ethernet:** interface `eno1`, connection name `Wired connection 1`, DHCP-managed
- **Registered:** `false` — the node is not currently registered in the live inventory snapshot, which explains the `unreachable` detection status and `drift: present`

### Drift Remediation

Since `drift: present` is reported, the node needs to be brought online and re-discovered. Once reachable, running both playbooks in sequence (`setup-agx-orin.yml` → `tune-agx-architect.yml`) will reconcile defined intent with live state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — a complete computer (CPU, GPU, memory controller, I/O) integrated onto a single chip. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before answering, grounding responses in real data. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and API for general-purpose GPU computing. |
| **nvgpu** | NVIDIA GPU driver/kernel module — the low-level interface between the OS and the Jetson's GPU hardware. |
| **MAXN** | Maximum Performance — the highest Jetson power mode (mode 0), enabling all CPU/GPU cores at full clock speed. |
| **nvpmodel** | NVIDIA Power Model CLI — tool to switch between predefined power/clock profiles on Jetson devices. |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and EMC (external memory controller) clocks to maximum, disabling dynamic frequency scaling. |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp for storing quantized model weights. |
| **UD-IQ4_XS** | A quantization scheme — "Ultra Dense, 4-bit, Extra Small" — compressing model weights to ~4 bits per parameter to fit large models in limited VRAM. |
| **Context size** | The maximum number of tokens (word fragments) the model can "see" at once — 65,536 tokens ≈ ~50,000 words. |
| **Drift** | The difference between *defined* intent (what the config

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:15 AM EST.*
