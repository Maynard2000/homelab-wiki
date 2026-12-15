# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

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

### Services

Three systemd-managed services run on `agx-orin`, each serving a distinct layer of the AI stack:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API backend |
| qdrant | 6333 | `qdrant.service` | Vector database |

A future **vision-model** service is planned (state: `on-demand`) but has no port or unit assigned yet.

### Loaded Model

The `llama-server` instance serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a **35-billion-parameter Mixture-of-Experts** model (Qwen4-35B-A3B) quantised to **IQ4_XS** format and split across two GGUF shards. The `UD` prefix indicates an **Unsloth Dynamic** quantisation recipe. At 65 536 tokens of context, it handles long-horizon reasoning tasks that the tier-1 node's 7B model cannot.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets the Jetson to **MAXN** power mode (all CPU cores and GPU clocks unlocked).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking during inference.

These are applied both at boot (via a dedicated systemd oneshot unit) and re-applied when the tuning playbook runs.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from a fresh state:

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | `eno1` via NetworkManager, DHCP reservation |
| CUDA env vars | `/etc/profile.d/cuda.sh` sets `PATH` + `LD_LIBRARY_PATH` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) |
| Docker | Started and enabled |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB API) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

The `llama-server` binds to `0.0.0.0:8080`, making it reachable from other homelab nodes. The tier-1 node (`maynard-Z170N-Gaming-5`) also runs its own `llama-server` on port 8080 with a different model (`qwen2.5-coder-7b`), so routing logic must distinguish between the two by hostname.

### Systemd Units

**`llama-server.service`** — deployed by `tune-agx-architect.yml`:

- Binary: `/opt/llama.cpp/build/bin/llama-server`
- Model path: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- Context size: `65536`
- Runs as user `maynard`
- Binds `0.0.0.0:8080`

**`jetson-clocks.service`** — deployed by `setup-agx-orin.yml`:

- Type: `oneshot` with `RemainAfterExit=yes`
- ExecStart: `/usr/bin/jetson_clocks`
- WantedBy: `multi-user.target`

### Ansible Playbooks

| Playbook | Repo | Purpose |
|---|---|---|
| `setup-agx-orin.yml` | lab-runner | Baseline provisioning |
| `tune-agx-architect.yml` | lab-runner | Power + llama-server config |

Both target `hosts: agx-orin` with `become: true`. The tuning playbook is idempotent — it re-deploys the systemd unit and re-applies power settings on every run.

### Drift & Reachability

The node is currently **unreachable** (`status.detected: unreachable`). This means:

- Discovery cannot confirm running services or loaded models.
- Detected roles are empty in `profile_infra.yaml`.
- The **defined** intent (all three services enabled, Qwen4-35B loaded) remains the authoritative source of truth.

When the node comes back online, a discovery refresh should populate the `detected` fields and clear the drift flag.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before answering, grounding its responses in real data. |
| **SoC** | System on a Chip — all major computing components (CPU, GPU, memory controller) integrated onto a single chip. |
| **GPU** | Graphics Processing Unit — a specialised processor optimised for parallel math, widely used for AI inference. |
| **nvgpu** | NVIDIA GPU kernel driver — the Linux driver stack for NVIDIA graphics hardware. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:50 AM EST.*
