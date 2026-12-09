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
| **RAM** | 16 GB DDR4-2133 (2× 8 GB G.Skill F4-3200C16-8GTZ; 2 slots free, max 64 GB) |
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

### llama-server

The node's sole service is **llama-server**, an OpenAI-compatible inference server built on llama.cpp. It is managed as a systemd unit (defined in inventory as `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`) and is set to **enabled** at boot.

| Attribute | Value |
|---|---|
| **Service name** | `llama-server` |
| **Port** | `8080` |
| **State** | Enabled / Running |
| **Loaded model** | `qwen2.5-coder-7b` |

**What it does:** `llama-server` loads the qwen2.5-coder-7b GGUF model into the GTX 1080 Ti's VRAM and exposes an HTTP API on port 8080. Other nodes in the homelab (and the orchestrator) send inference requests to this endpoint. The model is a 7-billion-parameter code-focused LLM — a good fit for the node's planned `code-scout` future role.

**Data flow:**

1. A request arrives at `192.168.1.103:8080` via the Killer E2400 GbE interface (`enp9s0`).
2. `llama-server` processes the prompt using GPU-accelerated inference on the GTX 1080 Ti.
3. The response is returned over the same HTTP connection.

---

## Deployment & Wiring

### How It's Configured

The node's intent is declared in **`profile_infra.yaml`** under the `maynard-Z170N-Gaming-5` key. This file is the authoritative source of truth for what the node *should* be running. The hardware reality is captured in **`maynard-z170n-gaming-5.yaml`**, a probed snapshot (last probed `2026-12-08T00:36:27Z`) containing raw system data — CPU topology, memory slots, PCI devices, block devices, and NIC state.

### Drift Status

| Defined State | Detected State | Drift |
|---|---|---|
| `active` | `active` | **None** |

The node is fully aligned: the service defined in `profile_infra.yaml` matches what discovery found running on the machine. The loaded model (`qwen2.5-coder-7b` on `:8080`) is confirmed in both the defined and detected service lists.

### Network Identity

- **Primary IP:** `192.168.1.103`
- **SSH port:** Defined via inventory variable (`${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`)
- **FQDN:** Defined via inventory variable (`${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`)
- **Wired NIC:** `enp9s0` — Qualcomm Atheros Killer E2400, 1000 Mb/s, MAC `1c:1b:0d:06:62:2b`
- **Wireless NIC:** `wlp10s0` — Intel Wireless 8260, up, MAC `44:85:00:b0:4d:de`

### Storage Layout

| Device | Model | Size | Type |
|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 2 TB | NVMe |
| `sda`–`sdc` | Hitachi HUA723020ALA641 | 1.8 TB each | SATA HDD |
| `sdd` | OCZ-Vector180 | 112 GB | SATA SSD |

The NVMe drive is the likely home for the model weights, given its speed advantage for the large sequential reads required during model loading. The three 1.8 TB HDDs provide bulk storage capacity.

### Memory Expansion Path

Two of four DIMM slots are free (ChannelA-DIMM1 and ChannelB-DIMM1). The board supports up to 64 GB total. Current population is 16 GB (2× 8 GB DDR4-2133 in dual-channel configuration). Adding matched DIMMs to the empty slots would increase headroom for larger models or KV-cache expansion.

---

## Summary

maynard-Z170N-Gaming-5 is a compact, purpose-built inference node. Its GTX 1080 Ti with 11 GB VRAM runs qwen2.5-coder-7b via `llama-server` on port 8080, serving as the homelab's fast-response tier-1 worker. The node is drift-free, fully registered, and has clear expansion paths in both RAM and future role assignments (`code-scout`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:30 AM EST.*
