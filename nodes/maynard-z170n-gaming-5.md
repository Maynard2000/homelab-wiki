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

The sole service on this node is **llama-server**, a lightweight HTTP server that hosts a GGUF-format language model and exposes an OpenAI-compatible API.

- **Port:** 8080
- **State:** enabled (systemd), running (detected)
- **Model:** `qwen2.5-coder-7b` — a 7-billion-parameter code-focused model
- **Unit:** managed via systemd (defined in inventory as `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`)

The service is confirmed running with the model loaded at `:8080 -> qwen2.5-coder-7b`.

---

## Deployment & Wiring

### How It's Configured

The node is declared in **`profile_infra.yaml`** under the `nodes.maynard-Z170N-Gaming-5` key. This profile defines:

- **Endpoint:** IP `192.168.1.103`, SSH on standard port, FQDN resolved from inventory
- **Hardware specs:** CPU, memory, accelerator — all cross-referenced against live probes
- **Roles:** defined, detected, and future role assignments
- **Services:** defined intent (llama-server on configured port/unit) vs. detected reality (llama-server running on 8080 with qwen2.5-coder-7b)

### Drift Status

| State | Value |
|---|---|
| **Defined** | active |
| **Detected** | active |
| **Drift** | none |

No drift — the node's running state matches its declared intent exactly.

### Network Path

- **Primary interface:** `enp9s0` (Qualcomm Atheros Killer E2400) at 1000 Mb/s
- **MAC:** `1c:1b:0d:06:62:2b`
- **Driver:** `alx`
- **Secondary:** `wlp10s0` (Intel Wireless 8260, `iwlwifi` driver) — up but unused for primary traffic

### Storage Layout

| Device | Model | Size | Type |
|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 1.8 TB | NVMe |
| `sda`–`sdc` | Hitachi HUA723020ALA641 | 1.8 TB each | SATA HDD |
| `sdd` | OCZ-Vector180 | 111.8 GB | SATA SSD |

The NVMe drive (`nvme0n1`) hosts the OS and model files, providing fast sequential reads for model loading. The three 1.8 TB HDDs offer bulk storage capacity.

### Data Flow

1. **Orchestrator** dispatches inference requests to `192.168.1.103:8080`
2. **llama-server** receives the request, runs inference on the GTX 1080 Ti using the qwen2.5-coder-7b model
3. **Response** returns via the same HTTP endpoint

This node operates as a **bare-metal-inference** worker — no Docker or containerization layer. The `llama-server` process runs directly on the host, managed by systemd, giving it full access to the GPU's 11 GB VRAM without container overhead.

---

## Key Takeaways

- **Purpose:** Fast, code-focused inference for latency-sensitive tasks
- **Bottleneck:** 16 GB RAM is the ceiling — 2 free DIMM slots allow expansion to 64 GB
- **GPU dependency:** The GTX 1080 Ti (driver 580.196.07) is essential; the 7B model fits within its 11 GB VRAM
- **Future role:** `code-scout` is planned but not yet active — no future services defined

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:49 PM EST.*
