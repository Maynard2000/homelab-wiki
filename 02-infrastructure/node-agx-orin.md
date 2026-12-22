# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves the homelab as the **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag [API](/glossary#api) — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: none` — all defined services are detected as running and match intent.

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

---

## Configuration & Components

### Services

Three systemd-managed services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

A future **vision-model** service is planned (on-demand state) but not yet deployed.

### LLM Inference (llama-server)

The `llama-server` binary lives at `/opt/llama.cpp/build/bin/llama-server` and loads the model file `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. Key runtime parameters from the tuning playbook:

| Parameter | Value |
|---|---|
| Bind host | `0.0.0.0` |
| Bind port | `8080` |
| Context size | `65536` tokens |
| Service user | `maynard` |

The server binds to all interfaces, making it reachable from other homelab nodes for inference requests.

### Power & Clock Configuration

The node runs at **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU cores at full clock speeds.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot unit, `After=multi-user.target`, `RemainAfterExit=yes`) and are also re-applied by the `tune-agx-architect.yml` playbook before deploying the llama-server unit.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** configured on interface `eno1` with DHCP (connection name: "Wired connection 1") for Pi-hole DHCP reservation
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (`PATH` and `LD_LIBRARY_PATH` pointing to `/usr/local/cuda`)
- **Baseline packages**: curl, git, htop, tmux, cmake, build-essential, python3-venv
- **[Docker](/glossary#docker)** started and enabled
- **Safe apt upgrades** applied on first run

---

## Deployment & Wiring

### Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, packages, CUDA, power) |
| `tune-agx-architect.yml` | Deploy/update llama-server unit for Architect role |

### Systemd Units

**`jetson-clocks.service`** — oneshot, locks clocks at boot:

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

**`llama-server.service`** — deployed by `tune-agx-architect.yml`:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target
```

The full unit content is templated in the playbook and copied to `/etc/systemd/system/llama-server.service`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector DB) | HTTP |

### Drift Detection

`profile_infra.yaml` compares **defined** (operator intent) against **detected** (machine-observed) state. All three services match — ports, states, and loaded model (`Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on `:8080`) are confirmed. Drift is `none`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector store before generating a response, improving factual accuracy. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for RAG pipelines. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **GGUF** | GPT-Generated Unified Format — a binary file format for storing quantized LLM weights, used by llama.cpp. |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit eXtra Small) that compresses model weights to ~4 bits per parameter, reducing memory usage at minimal quality loss. |
| **nvpmodel** | NVIDIA's power-model CLI tool for Jetson devices; mode 0 = MAXN (maximum performance). |
| **jetson_clocks** | A Jetson utility that locks CPU/GPU/memory clocks to maximum frequency for consistent peak performance. |
| **MAXN** | Maximum Performance mode on Jetson — all cores and GPU at full clock, highest power draw. |
| **systemd** | The init system and service manager on Linux;

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:15 PM EST.*
