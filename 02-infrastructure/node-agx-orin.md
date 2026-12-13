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
| Detected (live) | tier-2-deep-strategist, edge-ai-worker |
| Future (planned) | vision-inference, ml-offload |

No drift exists between defined and detected state — the node matches its intended configuration exactly.

---

## Configuration & Components

### Services

Three services run persistently on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit File | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled / running |
| raphael-rag | 8002 | `raphael-rag.service` | enabled / running |
| llama-server | 8080 | `llama-server.service` | enabled / running |

A future on-demand service (`vision-model`) is planned but not yet deployed.

### Loaded Model

The `llama-server` instance serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model quantised with Unsloth Dynamic IQ4_XS compression, split across two shards. The model runs at **65 536 tokens** of context, bound to `0.0.0.0:8080`.

### Key Paths

| Item | Path |
|---|---|
| llama-server binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model directory | `/opt/models/UD-IQ4_XS/` |
| CUDA profile script | `/etc/profile.d/cuda.sh` |

---

## Deployment & Wiring

### Network Configuration

The node is configured with a static IP via the `setup-agx-orin.yml` Ansible playbook:

| Setting | Value |
|---|---|
| Static IP | `192.168.1.128/24` |
| Gateway | `192.168.1.1` |
| DNS | `192.168.1.2`, `1.1.1.1` |
| Interface | `eno1` (Wired connection 1) |

Network configuration is applied through `nmcli` (NetworkManager CLI) with a connection reload triggered only on change.

### Power & Clock Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

1. **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at highest clocks).
2. **`jetson_clocks`** — locks CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking during inference.

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clock locking persists across reboots.

### systemd Unit: llama-server

The Architect-role systemd unit deployed by the tuning playbook:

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

The service runs as user `maynard` with `become: true` in the playbook context.

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline: static IP, sudo, apt packages, CUDA PATH, power mode, Docker |
| `tune-agx-architect.yml` | Role-specific: MAXN clocks, llama-server unit with Qwen4-35B config |

The baseline playbook installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, and `python3-venv`, then configures CUDA environment variables in `/etc/profile.d/cuda.sh` and ensures Docker is started and enabled.

### Drift Status

| State | Value |
|---|---|
| Defined | active |
| Detected | active |
| Drift | **none** |

The node is fully converged — all defined services are running, all detected roles match intent, and no unplanned services or configuration deviations exist.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance embedded Jetson modules (Advanced GPU eXperience). |
| **SoC** | System on a Chip — all major computing components (CPU, GPU, memory controller) integrated onto a single chip. |
| **GGUF** | A binary file format for storing large language models, optimised for use with llama.cpp. |
| **IQ4_XS** | A quantisation scheme (4-bit, extra-small) that compresses model weights to reduce memory usage with minimal quality loss. |
| **UD** | Unsloth Dynamic — a quantisation method by Unsloth AI that selectively preserves important weights. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration. |
| **nvgpu** | NVIDIA GPU kernel driver module on Tegra/ARM platforms. |
| **MAXN** | Maximum Performance power mode on Jetson devices (mode 0), enabling all cores at full clock. |
| **nvpmodel** | NVIDIA's command-line tool for switching Jetson power modes. |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/EMC frequencies to maximum for sustained performance. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents into an LLM's context to improve factual accuracy. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for RAG. |
| **nmcli** | NetworkManager

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:28 PM EST.*
