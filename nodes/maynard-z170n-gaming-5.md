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

Both defined and detected roles match — no drift.

---

## Services

### Active Service: `llama-server`

| Attribute | Value |
|---|---|
| **Name** | `llama-server` |
| **Port** | `8080` |
| **State** | Running (detected) / Enabled (defined) |
| **Model** | `qwen2.5-coder-7b` |
| **Unit** | Managed via systemd (unit name from inventory) |

**What it does:** `llama-server` is an OpenAI-compatible HTTP inference server built on llama.cpp. It loads the `qwen2.5-coder-7b` GGUF model into the GTX 1080 Ti's VRAM and exposes a REST API on port 8080 for text generation, chat completions, and code-related tasks. The orchestrator routes requests to this node when it needs fast, code-focused inference.

**Data flow:**
1. The orchestrator (running on the control plane) selects `maynard-Z170N-Gaming-5` based on its `tier-1-fast-tactician` role and the task's latency requirements.
2. Requests hit `192.168.1.103:8080` over the wired GbE link (`enp9s0`).
3. The model runs entirely on-GPU (GTX 1080 Ti, 11 GB VRAM) with no container overhead — true bare-metal inference.
4. Responses stream back to the orchestrator for further processing or delivery.

---

## Deployment & Wiring

### How It's Configured

The node is declared in **`profile_infra.yaml`** under the `nodes.maynard-Z170N-Gaming-5` key. This file is the authoritative source of intent for the entire homelab. Key fields:

- **`registered: true`** — the node is known to the orchestrator and included in routing decisions.
- **`endpoint`** — IP, SSH port, and FQDN resolved from `inventory.json` via variable substitution (`${INVENTORY.maynard-Z170N-Gaming-5.*}`).
- **`services.defined`** — declares `llama-server` on the inventory-defined port, managed by a systemd unit, in `enabled` state.
- **`services.detected`** — confirms `llama-server` is actually running on port `8080` serving `qwen2.5-coder-7b`.
- **`status.drift: none`** — defined intent matches detected reality.

### Hardware Probe Data

The file **`maynard-z170n-gaming-5.yaml`** contains raw hardware probe results (last probed `2026-12-08T00:36:27Z`). This includes:

- Full `dmidecode`-style memory slot mapping (2 of 4 slots populated)
- `lscpu` output confirming 8 logical CPUs, 4 cores, 2 threads/core
- `nvidia-smi`-style GPU line: GTX 1080 Ti, 11264 MiB, driver 580.196.07
- Block device listing (3× 1.8 TB HDDs, 1× 112 GB SSD, 1× 2 TB NVMe)
- NIC details with MAC addresses and link speeds
- PCI device enumeration for SATA, VGA, Ethernet, WiFi, and NVMe controllers

### Network Access

- **Primary:** `192.168.1.103` over wired GbE (`enp9s0`, Qualcomm Atheros Killer E2400)
- **Fallback:** WiFi via `wlp10s0` (Intel Wireless 8260) — up but no speed reported
- **SSH:** Standard port 22 (from inventory)

### Storage Layout

- **NVMe (nvme0n1):** Samsung 970 EVO Plus 2 TB — primary OS and model storage for fast load times
- **SATA SSD (sdd):** OCZ-Vector 180 112 GB — secondary/boot or cache
- **SATA HDDs (sda, sdb, sdc):** 3× Hitachi 1.8 TB — bulk storage, likely backups or archival

---

## Drift & Health Status

| Field | Value |
|---|---|
| **Defined** | Active |
| **Detected** | Active |
| **Drift** | None |
| **Loaded Models** | `:8080 → qwen2.5-coder-7b` |

No drift means the orchestrator's intent (run `llama-server` with a coder model on port 8080) matches exactly what's observed on the machine. The node is healthy and ready to accept inference requests.

---

## Summary

`maynard-Z170N-Gaming-5` is a lean, purpose-built inference node. A single GPU (GTX 1080 Ti) and a single model (`qwen2.5-coder-7b`) on a single port (

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:30 PM EST.*
