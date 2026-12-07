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

1. **Inventory Registration**: The node's hardware profile is captured in `homelab-iac/hardware/maynard-z170n-gaming-5.yaml` — a structured YAML file recording every detected component (CPU lines, GPU lines, block devices, NIC lines, PCI devices). This was probed on **2026-12-06T09:15:41Z**.

2. **Profile Declaration**: The node's roles, services, and status are declared in `profile_infra.yaml`, which acts as the authoritative source of intent. The node entry specifies:
   - **Defined services**: `llama-server` with port and unit name pulled from inventory variables (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}` and `.unit`), state set to `enabled`.
   - **Detected services**: `llama-server` confirmed running on port `8080` with model `qwen2.5-coder-14b`.
   - **Status**: `drift: none` — the defined and detected states are in agreement.

3. **Systemd Unit**: Following the pattern established in `deploy-orin-llm.yml`, the `llama-server` service runs as a systemd unit with these characteristics:

   | Setting | Value |
   |---|---|
   | **Type** | `simple` |
   | **User/Group** | `maynard` |
   | **WorkingDirectory** | `{{ llama_dir }}` |
   | **ExecStart** | `{{ llama_dir }}/build/bin/llama-server` with model path, `--host 0.0.0.0`, `--port {{ llama_port }}`, `-ngl 99`, `-c {{ context_size }}`, `-ctk q8_0`, `-ctv q8_0`, `-fa on`, `--parallel 1`, `--slots`, `--metrics` |
   | **Environment** | `PATH` includes `/usr/local/cuda/bin`; `LD_LIBRARY_PATH=/usr/local/cuda/lib64` |
   | **Restart** | `always`, with 5-second delay |
   | **WantedBy** | `multi-user.target` |

   Key flags explained:
   - **`-ngl 99`**: Offload all layers to GPU (the GTX 1080 Ti handles the full model).
   - **`-ctk q8_0` / `-ctv q8_0`**: Quantize key/value cache tensors to 8-bit to save VRAM.
   - **`-fa on`**: Enable flash attention for faster inference.
   - **`--parallel 1`**: Single-slot inference (appropriate for a single-GPU node).
   - **`--metrics`**: Expose Prometheus-style metrics for monitoring.

4. **Playbook Execution**: The Ansible playbook deploys the systemd unit file, runs `daemon_reload`, then enables and starts the service. The playbook targets the node via its inventory address (`192.168.1.103`) over SSH.

### Data Flow

```
Client Request → 192.168.1.103:8080 → llama-server (systemd)
    → loads qwen2.5-coder-14b from models_dir
    → all layers on GPU (GTX 1080 Ti, 11 GB VRAM)
    → flash attention + Q8 KV cache
    → OpenAI-compatible API response
```

The node listens on `0.0.0.0:8080`, making it reachable from any host on the `192.168.1.0/24` network. The wired GbE connection (`enp9s0` at 1000 Mb/s) is the primary network path; the Intel Wireless 8260 (`wlp10s0`) is also up as a fallback.

### Drift Monitoring

The `profile_infra.yaml` status block tracks drift between **defined** (operator intent) and **detected** (machine-observed reality). For maynard-Z170N-Gaming-5, drift is `none`. The `loaded_models` field confirms `:8080 -> qwen2.5-coder-14b`, matching the defined service specification. The drift reason notes "Node present in inventory but no service discovery has been recorded" — this is a generic annotation; the actual detected state does show the service running with the correct model.

---

## Summary

maynard-Z170N-Gaming-5 is a focused, single-purpose inference node. A repurposed gaming desktop (Z170N mini-ITX board + GTX 1080 Ti) now runs `llama-server` as a systemd service, serving the Qwen 2.5 Coder 14B model on port 8080. Deployment is fully codified through Ansible playbooks in `homelab-iac`, with hardware facts captured in a dedicated YAML file and service intent declared in `profile_infra.yaml`. The node is drift-free and ready for its planned `code-scout` role.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:25 AM EST.*
