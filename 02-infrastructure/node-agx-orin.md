# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

A future **vision-model** service is planned with `on-demand` state; its port and unit are templated via inventory variables and not yet provisioned.

### Loaded Model

The `llama-server` instance on port **8080** serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model stored at `/opt/models/UD-IQ4_XS/`. The binary lives at `/opt/llama.cpp/build/bin/llama-server` and binds to `0.0.0.0:8080` with a context size of **65,536 tokens**.

### Power & Clock Configuration

The node is locked to maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to **MAXN** (maximum performance).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies.

A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures clocks are re-applied on every boot after `multi-user.target`.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

This playbook performs initial node configuration:

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | `nmcli` configures `eno1` via DHCP ("Wired connection 1") for Pi-hole reservation |
| Packages | `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv` |
| CUDA env | `/etc/profile.d/cuda.sh` sets `PATH` and `LD_LIBRARY_PATH` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` oneshot unit, enabled at boot |
| Docker | Ensures `docker` service is started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook configures `llama-server` for the Architect role:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

The playbook first ensures MAXN power mode and locked clocks (`nvpmodel -m 0`, `jetson_clocks`), then deploys the `llama-server.service` systemd unit to `/etc/systemd/system/llama-server.service`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant (vector DB) | HTTP |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Drift & Reachability

The node is currently **unregistered** (`registered: false`) and **unreachable** at discovery time. All detected roles and services are empty in the latest snapshot. The defined intent in `profile_infra.yaml` remains the authoritative source. Once the node comes back online, discovery should confirm the three services and the loaded model.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance Jetson embedded modules (Advanced GPU eXplorer). |
| **ARM64 / aarch64** | A 64-bit processor architecture originally designed for mobile/embedded devices; the Jetson uses this instead of x86. |
| **CUDA** | NVIDIA's parallel computing platform and API that lets software use the GPU for general-purpose processing. |
| **Docker** | A container platform that packages applications into isolated, portable units. |
| **GGUF** | A file format for storing large language models optimized for the llama.cpp inference framework. |
| **GPU** | Graphics Processing Unit — a specialized processor excellent at parallel math, repurposed here for AI inference. |
| **IQ4_XS** | A quantization scheme (4-bit extra-small) that compresses model weights to reduce memory usage with minimal quality loss. |
| **LLM** | Large Language Model — an AI model trained on text that can generate, reason about, and summarize language. |
| **MAXN** | The Jetson's maximum-performance power mode (mode 0), unlocking all CPU/GPU cores at full clock speed. |
| **nGPU** | NVIDIA GPU — the kernel-level driver interface for NVIDIA graphics hardware on Tegra/Jetson platforms. |
| **nvpmodel** | NVIDIA's command-line tool for switching the Jetson's power mode (performance vs. power-saving profiles). |
| **Pi-hole** | A network-level ad blocker that acts as a DNS server; the Jetson's DHCP reservation ensures a stable IP for it

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:10 PM EST.*
