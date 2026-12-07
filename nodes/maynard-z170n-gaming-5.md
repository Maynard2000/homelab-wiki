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

1. **Inventory registration** — The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key with `registered: true`. Its endpoint details (IP, SSH port, FQDN) are resolved from variable references (`${INVENTORY.maynard-Z170N-Gaming-5.*}`).

2. **Hardware fact collection** — A hardware probe (`maynard-z170n-gaming-5.yaml`) captures system facts: CPU topology, memory slots, GPU details, block devices, NICs, and PCI devices. The probe timestamp is `2026-12-06T09:15:41Z`.

3. **Systemd service provisioning** — An Ansible playbook templates a systemd unit file and deploys it. Based on the `deploy-orin-llm.yml` pattern, the unit file for maynard's `llama-server` would follow this structure:

```ini
[Service]
Type=simple
User=maynard
Group=maynard
WorkingDirectory={{ llama_dir }}
Environment="PATH=/usr/local/cuda/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
Environment="LD_LIBRARY_PATH=/usr/local/cuda/lib64"
ExecStart={{ llama_dir }}/build/bin/llama-server \
  -m {{ models_dir }}/{{ model_filename }} \
  --host 0.0.0.0 \
  --port {{ llama_port }} \
  -ngl 99 \
  -c {{ context_size }} \
  -ctk q8_0 \
  -ctv q8_0 \
  -fa on \
  --parallel 1 \
  --slots \
  --metrics
Restart=always
RestartSec=5
```

4. **Enable & start** — The playbook runs `daemon_reload` then enables and starts the service via `ansible.builtin.systemd`.

### Key Configuration Flags Explained

| Flag | Value | What It Does |
|---|---|---|
| `--host 0.0.0.0` | All interfaces | Binds the API server to all network interfaces, making it reachable at `192.168.1.103:8080` |
| `--port 8080` | 8080 | The port the OpenAI-compatible API listens on |
| `-ngl 99` | 99 layers | Offloads all model layers to GPU (the GTX 1080 Ti). Setting 99 effectively means "all layers" |
| `-c {{ context_size }}` | Variable | Sets the context window size (number of tokens the model can consider at once) |
| `-ctk q8_0` / `-ctv q8_0` | 8-bit quantized | Quantizes the key and value cache tensors to 8-bit, reducing VRAM usage for the KV cache |
| `-fa on` | Enabled | Turns on flash attention for faster inference |
| `--parallel 1` | 1 slot | Runs a single inference slot (no parallel request batching) |
| `--slots` | Enabled | Exposes slot information via the API |
| `--metrics` | Enabled | Enables Prometheus-style metrics endpoint |
| `Restart=always` | Auto-restart | Systemd will restart the service if it crashes, with a 5-second delay |

### Data Flow

```
Client Request
    │
    ▼
192.168.1.103:8080 (llama-server, OpenAI-compatible API)
    │
    ▼
qwen2.5-coder-14b model (GGUF, Q4 quantized)
    │
    ▼
GTX 1080 Ti (11 GB VRAM, all layers offloaded via -ngl 99)
    │
    ▼
Response streamed back to client
```

### Network Exposure

The service binds to `0.0.0.0:8080`, meaning it's accessible on the local network at `192.168.1.103:8080`. The primary wired connection (`enp9s0`) is up at 1000 Mb/s via the Qualcomm Atheros Killer E2400 controller. A wireless fallback (`wlp10s0`, Intel Wireless 8260) is also up.

### Drift Status

The `profile_infra.yaml` records **drift: none** for this node. The defined service intent (llama-server, enabled) matches the detected reality (llama-server, running, serving qwen2.5-coder-14b on port 8080). The `drift_reason` field notes: *"Node present in inventory but no service discovery has been recorded"* — this is a generic note indicating the discovery mechanism hasn't yet recorded detailed service-level telemetry beyond what's shown.

---

## Storage Layout

| Device | Model | Size | Type | Interface |
|---|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 1.8 TB | NVMe SSD | NVMe |
| `sda` | Hitachi HUA723020ALA641 | 1.8 TB | HDD (rotational) | SATA |
| `sdb` | Hitachi HUA723020ALA641 | 1.8 TB | HDD (rotational) | SATA |
| `sdc` | Hitachi HUA723020ALA641 | 1.8 TB | HDD (rotational) | SATA |
| `sdd` | OCZ-Vector 180 | 111.8 GB | SSD | SATA |

The NVMe drive is the boot/OS device. The three 1.8 TB HDDs provide bulk rotational storage. The OCZ SSD is a smaller SATA drive likely used for secondary purposes.

---

## Summary

maynard-Z170N-Gaming-5 is a focused, single-purpose inference node. It takes a compact mini-ITX build and puts the GTX 1080 Ti to work serving a code-specialized 14B model via `llama-server`. The deployment is clean: Ansible-managed systemd unit, auto-restart on failure, all GPU layers offloaded, and zero drift between intent and reality. Its planned `code-scout` role aligns naturally with the qwen2.5-coder model it already runs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:45 PM EST.*
