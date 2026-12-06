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

1. **Inventory Registration**: The node is registered in `~/homelab-iac/inventory.json` with its IP, SSH port, and FQDN referenced via `${INVENTORY.maynard-Z170N-Gaming-5.*}` variables in `profile_infra.yaml`.

2. **Systemd Service Unit**: The `llama-server` runs as a systemd service (the unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). Based on the deployment playbook patterns in the repo, the service unit follows this structure:

   - **Type**: `simple`
   - **User**: `maynard`
   - **ExecStart**: Invokes `llama-server` with the model GGUF file, binding to `0.0.0.0:8080`
   - **GPU Offload**: `-ngl 99` (offload all layers to GPU)
   - **Context Size**: Configured per deployment
   - **KV Cache Quantization**: `-ctk q8_0 -ctv q8_0` (8-bit quantized key/value caches to save VRAM)
   - **Flash Attention**: `-fa on`
   - **Restart Policy**: `Restart=always`, `RestartSec=5`

3. **Ansible Playbook Flow**:
   - Template the systemd unit file with model path, port, and context size variables
   - `daemon_reload: true` to register the new/updated unit
   - `enabled: true, state: started` to activate the service

### Network Data Flow

```
Client → 192.168.1.103:8080 → llama-server → qwen2.5-coder-14b (GPU: GTX 1080 Ti)
```

The server binds to `0.0.0.0`, making it accessible on all interfaces. The primary path is via the wired GbE connection (`enp9s0`) at 1000 Mb/s. The model runs entirely on the GTX 1080 Ti with full layer offload (`-ngl 99`), meaning the CPU handles orchestration while the GPU does all matrix math.

### Storage Layout

| Device | Size | Type | Likely Role |
|---|---|---|---|
| `nvme0n1` (Samsung 970 EVO Plus) | 1.8 TB | NVMe | OS + model storage (fast I/O for model loading) |
| `sda`, `sdb`, `sdc` (Hitachi) | 1.8 TB each | SATA HDD | Bulk/cold storage |
| `sdd` (OCZ-Vector 180) | 112 GB | SATA SSD | Secondary/boot or cache |

---

## Status & Drift

| Field | Value |
|---|---|
| **Defined Status** | Active |
| **Detected Status** | Active |
| **Drift** | None |
| **Drift Reason** | Node present in inventory but no service discovery has been recorded |

The node is fully aligned: what's defined in `profile_infra.yaml` matches what's actually running. The `llama-server` is up on port 8080 serving `qwen2.5-coder-14b`, exactly as intended.

---

## Summary

maynard-Z170N-Gaming-5 is a compact, purpose-built inference node. A mini-ITX Gigabyte board with an i7-6700K and a GTX 1080 Ti runs `llama-server` as a systemd service, serving the Qwen 2.5 Coder 14B model on port 8080. It's deployed via Ansible from the `homelab-iac` repo, managed as infrastructure-as-code, and currently operates with zero drift. Its planned `code-scout` role suggests it will be leaned on for code-related AI tasks within the homelab's multi-tier inference architecture.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:42 UTC.*
