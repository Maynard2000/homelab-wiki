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

1. **Inventory Registration** — The node is registered in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key with its endpoint details (IP `192.168.1.103`, SSH port, FQDN) sourced from `inventory.json`.

2. **Hardware Probing** — A hardware YAML file (`maynard-z170n-gaming-5.yaml`) captures the full system inventory: CPU topology, memory slot population, GPU details, block devices, NICs, and PCI devices. This was last probed on **2026-12-06T09:15:41Z**.

3. **Systemd Service Deployment** — The `llama-server` is deployed as a systemd service. Based on the `deploy-orin-llm.yml` playbook pattern, the service unit is configured as follows:

| Systemd Property | Value | Purpose |
|---|---|---|
| `Type` | `simple` | Direct process execution |
| `User` / `Group` | `maynard` | Runs as the maynard user |
| `WorkingDirectory` | `{{ llama_dir }}` | llama.cpp build directory |
| `ExecStart` | `llama-server -m <model> --host 0.0.0.0 --port 8080 -ngl 99 -c <context> -ctk q8_0 -ctv q8_0 -fa on --parallel 1 --slots --metrics` | Full inference launch command |
| `Restart` | `always` | Auto-restart on failure |
| `RestartSec` | `5` | 5-second restart delay |
| `Environment` | `PATH` includes `/usr/local/cuda/bin`; `LD_LIBRARY_PATH=/usr/local/cuda/lib64` | CUDA runtime access |

4. **Key Flags Explained:**

| Flag | Meaning |
|---|---|
| `-ngl 99` | Offload all (99) layers to GPU — full GPU inference |
| `-ctk q8_0` / `-ctv q8_0` | Quantize key/value cache tensors to 8-bit for VRAM savings |
| `-fa on` | Enable flash attention for faster inference |
| `--parallel 1` | Single concurrent request slot |
| `--slots` | Expose slot-level API endpoints |
| `--metrics` | Enable Prometheus-style metrics endpoint |

### Data Flow

```
Client Request → 192.168.1.103:8080 → llama-server (systemd)
    → CUDA → GTX 1080 Ti (all layers, -ngl 99)
    → qwen2.5-coder-14b (Q4 quantized GGUF)
    → Response streamed back on :8080
```

The service binds to `0.0.0.0:8080`, making it reachable on the local network. The node communicates over the Killer E2400 GbE interface at full gigabit speed.

### Drift Monitoring

The `profile_infra.yaml` tracks three states — **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). For this node, defined and detected states are in perfect alignment: both show `llama-server` running on port 8080 with `qwen2.5-coder-14b` loaded. The `drift: none` status confirms no configuration divergence.

---

## Summary

maynard-Z170N-Gaming-5 is a purpose-built inference node: a compact mini-ITX system with a GTX 1080 Ti running `llama-server` under systemd, serving the Qwen 2.5 Coder 14B model via an OpenAI-compatible API on port 8080. It's deployed via Ansible from `homelab-iac`, monitored for drift through `profile_infra.yaml`, and positioned for a future `code-scout` role leveraging its code-specialized model.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:39 UTC.*
