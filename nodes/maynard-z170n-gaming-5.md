# Node Deep-Dive: maynard-Z170N-Gaming-5

## Overview

**maynard-Z170N-Gaming-5** is a bare-metal x86_64 inference node in the homelab, serving as a **tier-1-fast-tactician** and **bare-metal-inference** worker. It runs a single primary service — `llama-server` — hosting the **qwen2.5-coder-7b** model on port **8080**. The node is registered, active, and shows no drift between defined intent and detected reality.

---

## Hardware Specifications

| Component | Detail |
|---|---|
| **Board** | Gigabyte Z170N-Gaming 5 (mini-ITX) |
| **BIOS** | F5 (2016-04-25) |
| **CPU** | Intel Core i7-6700K @ 4.00 GHz (4C/8T, max 4.2 GHz) |
| **RAM** | 16 GB DDR4-2133 (2× 8 GB G.Skill F4-3200C16-8GTZ dual-channel; 2 slots free, max 64 GB) |
| **GPU** | NVIDIA GeForce GTX 1080 Ti — 11,264 MiB VRAM, 1987 MHz core, driver 580.196.07 |
| **Storage** | Samsung 970 EVO Plus 2 TB NVMe; 3× Hitachi HUA723020ALA641 1.8 TB HDDs; 1× OCZ-Vector 180 112 GB SSD |
| **Networking** | Qualcomm Atheros Killer E2400 GbE (`enp9s0`, 1000 Mb/s); Intel Wireless 8260 (`wlp10s0`, up) |
| **IP Address** | 192.168.1.103 |
| **Architecture** | x86_64 |

The GTX 1080 Ti's 11 GB of VRAM is the key constraint and enabler — it's what makes this node a viable inference target for a 7B-parameter model. The i7-6700K provides 4 physical cores with hyperthreading (8 logical CPUs), and the Samsung NVMe drive ensures fast model loading.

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
| **Name** | `llama-server` |
| **Port** | 8080 |
| **State** | Running (detected) / Enabled (defined) |
| **Model** | qwen2.5-coder-7b |
| **Unit** | systemd-managed (`llama-server.service`) |

This is the node's sole workload. `llama-server` is the HTTP inference server from the llama.cpp project, exposing an OpenAI-compatible API on port 8080. It loads the **qwen2.5-coder-7b** GGUF model into the GTX 1080 Ti's VRAM and serves token completions to upstream orchestrators.

---

## Deployment & Wiring

### How It's Deployed

The node is managed through the `homelab-iac` Ansible repository. The relevant playbook is `deploy-orin-llm.yml`, which creates a **systemd service unit** for `llama-server` on inference nodes. The service is:

- **Enabled** at boot (defined state)
- **Running** and confirmed active (detected state)
- **Managed by systemd** — no Docker containerization, consistent with the `bare-metal-inference` role

### Network Configuration

- **Primary interface**: `enp9s0` (Qualcomm Atheros Killer E2400) at 1000 Mb/s
- **Secondary interface**: `wlp10s0` (Intel Wireless 8260) — up but not primary
- **Static IP**: 192.168.1.103 on the local /24 network
- **Gateway**: 192.168.1.1
- **DNS**: 192.168.1.2 (Pi-hole), 1.1.1.1

### Data Flow

1. **Upstream orchestrators** (the harness/orchestrator layer) send inference requests to `maynard-Z170N-Gaming-5:8080`
2. **llama-server** processes the request using the qwen2.5-coder-7b model loaded in GPU VRAM
3. **Responses** stream back as OpenAI-compatible completions

### Drift Status

The node reports **zero drift** — the defined intent in `profile_infra.yaml` matches detected reality exactly. The service is running, the model is loaded, and the node is reachable at its expected endpoint.

---

## Storage Layout

| Device | Model | Size | Type |
|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 2 TB | NVMe (boot/OS) |
| `sda`–`sdc` | Hitachi HUA723020ALA641 | 1.8 TB each | SATA HDD (rotational) |
| `sdd` | OCZ-Vector 180 | 112 GB | SATA SSD |

The NVMe drive hosts the OS and likely the model weights for fast loading. The three 1.8 TB HDDs provide bulk rotational storage. The OCZ SSD is a smaller SATA drive, possibly repurposed or secondary.

---

## Key Takeaways

- This node is a **dedicated inference worker** — no other services run on it
- The **qwen2.5-coder-7b** model is optimized for code tasks, fitting the planned `code-scout` future role
- The **11 GB VRAM** on the GTX 1080 Ti comfortably holds a 7B model at Q4/Q5 quantization
- Deployment is **bare-metal via systemd** — no container overhead, minimal latency
- The node is **stable and drift-free**, making it a reliable tier-1 fast-response target in the homelab's inference hierarchy

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:24 AM EST.*
