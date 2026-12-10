# Node Deep-Dive: `maynard-Z170N-Gaming-5` (`192.168.1.103`)

## Overview

**maynard-Z170N-Gaming-5** is a bare-metal x86_64 inference node in the homelab. It serves as a **tier-1-fast-tactician** and **bare-metal-inference** worker, running a single primary service — `llama-server` — hosting the **qwen2.5-coder-7b** model on port **8080**. The node is registered, active, and shows **no drift** between defined intent and detected reality.

---

## Hardware Specifications

| Component | Detail |
|---|---|
| **Board** | Gigabyte Z170N-Gaming 5 (mini-ITX) |
| **BIOS** | F5 (2016-04-25) |
| **CPU** | Intel Core i7-6700K @ 4.00 GHz (4C/8T, max 4.2 GHz) |
| **RAM** | 16 GB DDR4-2133 (2× 8 GB G.Skill F4-3200C16-8GTZ) |
| **GPU** | NVIDIA GeForce GTX 1080 Ti — 11,264 MiB VRAM |
| **NVMe** | Samsung 970 EVO Plus 2 TB |
| **HDDs** | 3× Hitachi HUA723020ALA641 1.8 TB |
| **SSD** | OCZ-Vector 180 112 GB |
| **NIC (wired)** | Qualcomm Atheros Killer E2400 GbE (`enp9s0`, 1000 Mb/s) |
| **NIC (wifi)** | Intel Wireless 8260 (`wlp10s0`, up) |

The GTX 1080 Ti's 11 GB of VRAM is the key constraint and enabler — it's what makes this node a viable inference target for a 7B-parameter model. The i7-6700K provides 4 physical cores with hyperthreading (8 logical CPUs), and the Samsung NVMe drive ensures fast model loading. Two DIMM slots remain free (max 64 GB), offering a straightforward RAM upgrade path.

---

## Roles

| Role | Status | Meaning |
|---|---|---|
| `tier-1-fast-tactician` | Defined & Detected | Fast-response inference for latency-sensitive tasks |
| `bare-metal-inference` | Defined & Detected | Runs inference directly on hardware (no containerization) |
| `code-scout` | Future (planned) | Planned role for code-focused scouting/analysis |

Both defined and detected roles match — **zero drift**.

---

## Services

### What's Running

| Service | Port | State | Model |
|---|---|---|---|
| `llama-server` | 8080 | Running | qwen2.5-coder-7b |

This is the node's sole service. It is defined in `profile_infra.yaml` with a systemd unit (referenced via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`) and set to **enabled** at boot. The detected state confirms it is actively running and serving the **qwen2.5-coder-7b** model on port **8080**.

### What `llama-server` Does

`llama-server` is the HTTP inference endpoint built on llama.cpp. It loads a GGUF-format model into GPU VRAM and exposes an OpenAI-compatible API (chat completions, embeddings, etc.) on port 8080. Other nodes and the orchestrator send inference requests here; the node responds with generated tokens. Because this node runs **bare-metal** (no Docker), the service talks directly to the CUDA driver and GTX 1080 Ti with no containerization overhead.

### Loaded Models

- `:8080` → **qwen2.5-coder-7b**

This is the only model currently loaded. The 7B-parameter coder model fits comfortably within the 11 GB VRAM budget, leaving headroom for KV-cache during inference.

---

## Deployment & Wiring

### How It's Configured

The node's entire identity is declared in two places:

1. **`profile_infra.yaml`** — the homelab's infrastructure-as-code profile. It defines the node's roles, services, expected state, and drift semantics. The service definition uses inventory variable interpolation (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}`) to keep port and unit references DRY across the IaC repo.

2. **`maynard-z170n-gaming-5.yaml`** — the hardware probe snapshot. This file captures the node's physical inventory: CPU topology, memory slots, block devices, NICs, and PCI devices. It was last probed on **2026-12-08T00:36:27Z**.

### Network Endpoints

The node is reachable via:

- **IP**: `192.168.1.103`
- **SSH**: standard port (defined in inventory)
- **Inference API**: port `8080` (HTTP)
- **Primary NIC**: `enp9s0` at 1000 Mb/s (Qualcomm Atheros Killer E2400, driver `alx`)
- **Fallback NIC**: `wlp10s0` (Intel Wireless 8260, driver `iwlwifi`)

### Drift Status

| Defined | Detected | Drift |
|---|---|---|
| active | active | **none** |

The node's defined state (active, llama-server enabled on 8080) matches the detected reality exactly. No configuration drift exists.

---

## Storage Layout

| Device | Model | Size | Type |
|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 1.8 TB | NVMe |
| `sda` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdb` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdc` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdd` | OCZ-Vector180 | 111.8 GB | SATA SSD |

The NVMe drive is the primary boot/model storage. The three 1.8 TB HDDs provide bulk spinning-disk capacity. The OCZ SSD is a smaller SATA drive likely used for OS or swap.

---

## Summary

`maynard-Z170N-Gaming-5` is a focused, single-purpose inference node. Its GTX 1080 Ti runs qwen2.5-coder-7b via `llama-server` on port 8080, serving as the homelab's fast-response code inference endpoint. The node is drift-free, bare-metal, and managed entirely through the `homelab-iac` inventory system.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:40 PM EST.*
