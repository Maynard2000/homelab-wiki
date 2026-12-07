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

1. **Inventory Registration** — The node is registered in `profile_infra.yaml` with its endpoint details (IP `192.168.1.103`, SSH port, FQDN) and hardware specs. The hardware YAML at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml` stores probed facts (last probed 2026-12-06).

2. **Systemd Unit** — The `llama-server` runs as a systemd service (`Type=simple`) under the `maynard` user. Based on the `deploy-orin-llm.yml` playbook pattern, the unit file configures:

   - **Working directory**: `{{ llama_dir }}` (the llama.cpp build location)
   - **Environment**: CUDA paths set via `PATH` and `LD_LIBRARY_PATH` pointing to `/usr/local/cuda`
   - **ExecStart**: Invokes `llama-server` with the model GGUF file, binding to `0.0.0.0:8080`
   - **GPU offload**: `-ngl 99` (offload all layers to GPU)
   - **Context size**: Configured via `{{ context_size }}` variable
   - **KV-cache quantization**: `-ctk q8_0 -ctv q8_0` (8-bit quantized key/value caches to save VRAM)
   - **Flash attention**: `-fa on`
   - **Parallelism**: `--parallel 1 --slots --metrics`
   - **Restart policy**: `Restart=always`, `RestartSec=5`

3. **Playbook Execution** — Ansible templates the systemd unit file, runs `daemon_reload`, then enables and starts the service.

### Data Flow

```
Client Request → 192.168.1.103:8080 → llama-server (systemd)
    → loads qwen2.5-coder-14b GGUF from disk
    → offloads all layers to GTX 1080 Ti (11 GB VRAM)
    → returns OpenAI-compatible API response
```

### Key Ports & Interfaces

| Interface | Port | Protocol | Purpose |
|---|---|---|---|
| `enp9s0` | 8080 | HTTP | llama-server API (OpenAI-compatible) |
| `enp9s0` | 22 | SSH | Ansible management & remote access |

### Drift Status

The `profile_infra.yaml` records **drift: none** for this node. The defined service (llama-server on the inventory-specified port) matches the detected reality (llama-server running on port 8080 serving qwen2.5-coder-14b). The `drift_reason` field notes the node is present in inventory with no unrecorded service discovery discrepancies.

---

## Summary

maynard-Z170N-Gaming-5 is a focused, single-purpose inference node. Its GTX 1080 Ti handles all model computation via full GPU offload (`-ngl 99`), the 16 GB system RAM serves as overflow/host memory, and the entire stack is managed declaratively through Ansible with systemd ensuring the service stays up. It's a clean, minimal deployment — one model, one port, one job done well.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:18 AM EST.*
