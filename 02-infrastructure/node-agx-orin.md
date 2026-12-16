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

| Service | Port | Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned on-demand but not yet provisioned.

### Loaded Model

The `llama-server` instance runs **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35B-parameter Mixture-of-Experts model quantized to IQ4_XS format, split across two GGUF shards. The model path on disk is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at max frequency).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking during inference.

These are applied both at boot (via a dedicated systemd oneshot unit) and re-applied by the tuning playbook whenever the llama-server configuration is updated.

### llama-server systemd Unit

The `tune-agx-architect.yml` playbook deploys the following unit to `/etc/systemd/system/llama-server.service`:

| Setting | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Bind host | `0.0.0.0` |
| Bind port | `8080` |
| Context size | `65536` tokens |
| Service user | `maynard` |
| Ordering | `After=network.target` |

The unit description identifies it as the "AGX Orin Qwen4-35B Architect" role, distinguishing it from the tier-1 node's coder model.

---

## Deployment & Wiring

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The initial provisioning playbook configures the node from a fresh JetPack install:

1. **Passwordless sudo** for the `maynard` user via `/etc/sudoers.d/maynard`.
2. **Network** — configures the `eno1` interface ("Wired connection 1") via `nmcli` with DHCP (auto), relying on a Pi-hole DHCP reservation for a stable IP.
3. **System packages** — installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, and `python3-venv`.
4. **CUDA environment** — writes `/etc/profile.d/cuda.sh` to export `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
5. **Power mode** — runs `nvpmodel -m 0` immediately.
6. **Clock locking** — creates and enables `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) to lock clocks at every boot.
7. **Docker** — ensures the Docker daemon is started and enabled.

### Tuning Playbook (`tune-agx-architect.yml`)

Run after model deployment or configuration changes:

- Re-applies MAXN power mode and clock locks.
- Deploys the updated `llama-server.service` unit file with the correct model path, context size, and bind address.
- Reloads systemd and restarts the service.

### Network & Access

| Item | Detail |
|---|---|
| Interface | `eno1` (Wired connection 1) |
| IP assignment | DHCP via Pi-hole reservation |
| SSH | Standard port (from inventory) |
| Inference API | `0.0.0.0:8080` (all interfaces) |
| RAG API | Port `8002` |
| Qdrant | Port `6333` |

### Drift & Registration

The node is currently marked `registered: false` in `profile_infra.yaml` and reports `detected: unreachable`. This means discovery scans cannot reach it, so all detected roles and services are empty. The **defined** intent (three services, two active roles) remains the authoritative source. Once the node comes back online, a discovery refresh should populate the detected state and clear the drift flag.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules (Advanced GPU eXperience). |
| **ARM64 / aarch64** | A 64-bit processor architecture originally designed by ARM Holdings; used in mobile devices, embedded systems, and NVIDIA's Jetson line. |
| **CUDA** | NVIDIA's parallel computing platform and API that lets software use the GPU for general-purpose processing (not just graphics). |
| **Docker** | A platform for running applications in lightweight, isolated containers rather than directly on the host OS. |
| **GGUF** | The file format used by llama.cpp to store quantized large language models — a single file (or sharded set) containing weights and metadata. |
| **IQ4_XS** | A specific quantization scheme (4-bit, extra-small) that compresses model weights to reduce memory usage with minimal quality loss. |
| **LLM** | Large Language Model

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:40 AM EST.*
