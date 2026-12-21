# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — **Qdrant** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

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

---

## Configuration & Components

### Services

Three systemd services are defined and enabled on `agx-orin`:

| Service | Port | Unit File | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| qdrant | 6333 | `qdrant.service` | enabled |

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### LLM Model & Inference Config

The `llama-server` runs the **Qwen4-35B-A3B** model quantized to UD-IQ4_XS format, split across two GGUF shards:

- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Context size:** 65,536 tokens
- **Bind:** `0.0.0.0:8080` (all interfaces)
- **Service user:** `maynard`

The systemd unit is described as *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"* and starts after `network.target`.

### Power & Clock Management

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target` and stays active (`RemainAfterExit=yes`).
2. **Playbook enforcement** — the `tune-agx-architect.yml` playbook also runs `nvpmodel -m 0` and `jetson_clocks` before deploying the llama-server unit, ensuring clocks are locked even if the boot service hasn't fired.

### CUDA Environment

CUDA paths are configured via `/etc/profile.d/cuda.sh`:

```
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | `nmcli` configures "Wired connection 1" on `eno1` (DHCP) |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA PATH | `/etc/profile.d/cuda.sh` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot, boot) |
| Docker | Started and enabled |

**2. `tune-agx-architect.yml` — Architect Role Tuning**

| Task | Detail |
|---|---|
| Power/clocks | `nvpmodel -m 0` + `jetson_clocks` (idempotent) |
| llama-server unit | Deploys systemd unit to `/etc/systemd/system/llama-server.service` |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

### Drift & Reconciliation

The `profile_infra.yaml` snapshot (2026-12-03) shows `drift: present` with `detected: unreachable`. When the node comes back online, discovery should re-populate the detected roles and services. The RAG knowledge hits confirm that when reachable, all three services (qdrant, raphael-rag, llama-server) are observed **running** with the Qwen4-35B model loaded on port 8080 — matching the defined intent. No configuration changes are needed; the node simply needs network connectivity restored.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules (Advanced GPU eXperience). |
| **ARM64 / aarch64** | A 64-bit processor architecture used in mobile devices, embedded systems, and servers — as opposed to the x86_64 architecture of typical desktop CPUs. |
| **CUDA** | NVIDIA's parallel computing platform and API. Lets software tap into the GPU for general-purpose computation (not just graphics). |
| **Docker** | A container platform that packages applications into isolated, portable units called containers. |
| **GGUF** | A file format for storing large language models optimized for use with llama.cpp. Supports quantization and memory-mapped loading. |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math, repurposed here for AI inference. |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface on Jetson platforms, exposing the GPU to user-space libraries. |
| **nvpmodel** | NVIDIA's command-line tool on Jetson devices to switch between predefined power/performance modes (e.g., mode 0 = MAXN). |
| **jetson_clocks** | A Jetson utility that locks CPU, GPU, and memory clocks to their maximum frequencies for consistent peak

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:17 PM EST.*
