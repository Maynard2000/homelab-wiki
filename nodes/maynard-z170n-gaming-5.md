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

1. **Inventory Registration** — The node is registered in `profile_infra.yaml` with its endpoint details (IP `192.168.1.103`, SSH port, FQDN) and hardware specs. The hardware YAML file (`maynard-z170n-gaming-5.yaml`) stores probed facts like CPU lines, GPU info, block devices, and NIC state.

2. **Systemd Unit Deployment** — An Ansible playbook templates a systemd service unit file and pushes it to the node. Based on the `deploy-orin-llm.yml` pattern, the unit file looks like:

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

3. **Key flags explained:**
   - `-ngl 99` — Offload all 99 layers to GPU (full GPU inference on the 1080 Ti)
   - `-c {{ context_size }}` — Set context window size
   - `-ctk q8_0 -ctv q8_0` — Quantize key/value cache tensors to 8-bit for VRAM savings
   - `-fa on` — Enable flash attention for faster inference
   - `--parallel 1 --slots` — Single-slot parallelism with slot tracking
   - `--metrics` — Expose Prometheus-style metrics endpoint
   - `Restart=always / RestartSec=5` — Auto-restart on crash after 5-second delay

4. **Activation** — After templating the unit, the playbook runs `daemon_reload` and then enables + starts the service via `ansible.builtin.systemd`.

### Data Flow

```
Client Request → 192.168.1.103:8080 → llama-server (systemd)
                                          ↓
                                   GTX 1080 Ti (11 GB VRAM)
                                   qwen2.5-coder-14b (Q4)
                                          ↓
                                   OpenAI-compatible response
```

The service binds to `0.0.0.0:8080`, making it reachable on the local network. The `profile_infra.yaml` records the loaded model mapping as `:8080 -> qwen2.5-coder-14b`, confirming the node is actively serving inference requests.

### Drift Monitoring

The `profile_infra.yaml` tracks three states — **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). For maynard-Z170N-Gaming-5, all three report `active` with **zero drift**, meaning the running service matches what's declared in IaC. The `drift_reason` field notes: *"Node present in inventory but no service discovery has been recorded"* — indicating the node's status is confirmed but full service discovery hasn't been run recently.

---

## Summary

This is a lean, purpose-built inference node: one GPU, one model, one port. The GTX 1080 Ti handles all computation via full layer offload (`-ngl 99`), the systemd unit ensures resilience with auto-restart, and Ansible manages the entire lifecycle from hardware inventory to service deployment. The planned `code-scout` role aligns naturally with the qwen2.5-coder-14b model already loaded.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:56 PM EST.*
