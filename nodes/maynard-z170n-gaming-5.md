# Node Deep-Dive: maynard-Z170N-Gaming-5

## Overview

**maynard-Z170N-Gaming-5** is a bare-metal x86_64 inference node in the homelab, serving as a **tier-1-fast-tactician** and **bare-metal-inference** worker. It runs a single primary service — `llama-server` — hosting the **qwen2.5-coder-14b** model on port **8080**. The node is registered, active, and shows no drift between defined intent and detected reality.

---

## Hardware Specifications

| Component | Detail |
|---|---|
| **Board** | Gigabyte Z170N-Gaming 5 (mini-ITX) |
| **BIOS** | F5 (2016-04-25) |
| **CPU** | Intel Core i7-6700K @ 4.00 GHz (4C/8T, max 4.2 GHz) |
| **RAM** | 16 GB DDR4-2133 (2× 8 GB G.Skill F4-3200C16-8GTZ in dual-channel; 2 slots free, max 64 GB) |
| **GPU** | NVIDIA GeForce GTX 1080 Ti — 11,264 MiB VRAM, 1987 MHz core, driver 580.196.07 |
| **Storage** | Samsung 970 EVO Plus 2 TB NVMe (boot/OS); 3× Hitachi HUA723020ALA641 1.8 TB HDDs (rotational); 1× OCZ-Vector 180 112 GB SSD |
| **Networking** | Qualcomm Atheros Killer E2400 GbE (`enp9s0`, up at 1000 Mb/s); Intel Wireless 8260 (`wlp10s0`, up) |
| **IP Address** | 192.168.1.103 |
| **Architecture** | x86_64 |

The GTX 1080 Ti's 11 GB of VRAM is the key constraint and enabler here — it's what makes this node a viable inference target for a 14B-parameter model at Q4 quantization.

---

## Roles

| Role | Status | Meaning |
|---|---|---|
| `tier-1-fast-tactician` | Defined & Detected | Fast-response inference node for latency-sensitive tasks |
| `bare-metal-inference` | Defined & Detected | Runs inference directly on hardware (no containerization) |
| `code-scout` | Future (planned) | Planned role for code-focused scouting/analysis tasks |

---

## Services

### llama-server (Primary & Only Active Service)

| Property | Value |
|---|---|
| **Service Name** | `llama-server` |
| **Port** | 8080 |
| **State** | Enabled, running |
| **Loaded Model** | `qwen2.5-coder-14b` |
| **Drift** | None — defined intent matches detected reality |

This is a `llama.cpp`-based server that exposes an OpenAI-compatible API on port 8080. It serves the **Qwen 2.5 Coder 14B** model, which is a code-specialized language model well-suited for the node's planned `code-scout` role.

---

## Deployment & Wiring

### How It's Deployed

The node is managed through the `homelab-iac` repository using Ansible playbooks. Based on the playbook patterns visible in the repo (e.g., `deploy-orin-llm.yml`), the deployment follows this structure:

1. **Inventory Registration** — The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key with `registered: true`. Its endpoint details (IP, SSH port, FQDN) are resolved from variable references (`${INVENTORY.maynard-Z170N-Gaming-5.*}`).

2. **Hardware Fact Collection** — A hardware probe (`maynard-z170n-gaming-5.yaml`) captures system specs, memory slots, CPU topology, GPU details, block devices, NICs, and PCI devices. The last probe was recorded at **2026-12-06T09:15:41Z**.

3. **Systemd Service Provisioning** — Following the pattern in `deploy-orin-llm.yml`, the `llama-server` service is deployed as a **systemd unit** with the following characteristics:

| Systemd Property | Value | Purpose |
|---|---|---|
| `Type` | `simple` | Direct process, no fork-on-exec |
| `User` / `Group` | `maynard` | Runs as the maynard user account |
| `WorkingDirectory` | `{{ llama_dir }}` | llama.cpp build directory |
| `ExecStart` | `{{ llama_dir }}/build/bin/llama-server` | The compiled llama-server binary |
| `Environment PATH` | Includes `/usr/local/cuda/bin` | CUDA toolkit on PATH |
| `Environment LD_LIBRARY_PATH` | `/usr/local/cuda/lib64` | CUDA shared libraries |
| `Restart` | `always` | Auto-restart on crash |
| `RestartSec` | `5` | 5-second cooldown between restarts |

4. **Key Runtime Flags** — The `llama-server` invocation uses these critical flags:

| Flag | Value | What It Does |
|---|---|---|
| `-m` | `{{ models_dir }}/{{ model_filename }}` | Path to the GGUF model file |
| `--host` | `0.0.0.0` | Listen on all interfaces (reachable at 192.168.1.103:8080) |
| `--port` | `{{ llama_port }}` (resolves to **8080**) | API port |
| `-ngl` | `99` | Offload all layers to GPU (maximizes GTX 1080 Ti usage) |
| `-c` | `{{ context_size }}` | Context window length |
| `-ctk` / `-ctv` | `q8_0` | Quantized key/value cache to save VRAM |
| `-fa` | `on` | Flash Attention enabled for faster inference |
| `--parallel` | `1` | Single concurrent request slot |
| `--slots` | (flag) | Expose slot information via API |
| `--metrics` | (flag) | Enable Prometheus-style metrics endpoint |

### Data Flow

```
Client Request → 192.168.1.103:8080 → llama-server (systemd)
    → GPU: GTX 1080 Ti (all layers, -ngl 99)
    → Model: qwen2.5-coder-14b (GGUF, Q4 quantization)
    → Response streamed back via OpenAI-compatible API
```

The node runs **bare-metal** — no Docker, no containers. The `bare-metal-inference` role confirms this. The service binds to `0.0.0.0:8080`, making it accessible over the local network via the Killer E2400 GbE interface at 1000 Mb/s.

### Drift Status

The `profile_infra.yaml` records **drift: none** for this node. The defined service intent (llama-server on the configured port, state enabled) matches the detected reality (llama-server running on port 8080, serving qwen2.5-coder-14b). The `drift_reason` field notes: *"Node present in inventory but no service discovery has been recorded"* — meaning the match is based on the last known state rather than continuous discovery.

---

## Summary

maynard-Z170N-Gaming-5 is a focused, single-purpose inference node. A Skylake-era i7-6700K paired with a GTX 1080 Ti runs `llama-server` as a systemd-managed service, serving the Qwen 2.5 Coder 14B model on port 8080 with full GPU offloading, flash attention, and quantized KV cache. It's deployed via Ansible from `homelab-iac`, registered in `profile_infra.yaml`, and currently operating with zero drift from its defined intent.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:35 UTC.*
