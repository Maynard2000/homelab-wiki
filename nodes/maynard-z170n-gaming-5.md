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

Both defined and detected roles match exactly — no drift.

---

## Services

### llama-server

The sole service on this node is **llama-server**, a lightweight HTTP server that hosts a GGUF-format language model and exposes an OpenAI-compatible API.

- **Defined state:** enabled, port managed via inventory variable `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}`
- **Detected state:** running on port **8080**, serving model **qwen2.5-coder-7b**
- **Systemd unit:** `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` (referenced in `profile_infra.yaml`)
- **Loaded models:** `:8080 → qwen2.5-coder-7b`

The service runs as a bare-metal systemd unit — no Docker or container runtime is involved. This is consistent with the `bare-metal-inference` role. The node is **not** running Docker (the `docker` field is inventory-managed but no containerized services are defined or detected).

---

## How It's Wired Together

### Network & Access

- **Primary IP:** `192.168.1.103`
- **SSH:** Standard port 22 (inventory-managed via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`)
- **Inference API:** Port **8080** — reachable on the local network for orchestrator dispatch

### Data Flow

1. The homelab orchestrator sends inference requests to `192.168.1.103:8080`
2. `llama-server` processes them using the **qwen2.5-coder-7b** model loaded into the GTX 1080 Ti's VRAM
3. Responses return over the same HTTP endpoint

### Configuration Management

- **Node definition:** `maynard-z170n-gaming-5.yaml` — hardware probe data (CPU, memory, GPU, block devices, NICs, PCI devices), last probed `2026-12-08T00:36:27Z`
- **Service & role intent:** `profile_infra.yaml` — defines roles, services, expected state, and drift tracking
- **Inventory source:** `~/homelab-iac/inventory.json` (snapshot `2026-12-03T13:50:21Z`)

### Drift Status

| Defined | Detected | Drift |
|---|---|---|
| active | active | **none** |

No drift means the node's observed state matches its declared intent perfectly. The orchestrator can route work to this node with confidence.

---

## Storage Layout

| Device | Model | Size | Type |
|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 1.8 TB | NVMe |
| `sda` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdb` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdc` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdd` | OCZ-Vector 180 | 112 GB | SATA SSD |

The NVMe drive is the primary boot/model storage. The three 1.8 TB HDDs provide bulk storage capacity. The OCZ SSD is a smaller secondary drive.

---

## Summary

This node is a lean, purpose-built inference machine. One GPU, one model, one service — no container overhead, no complexity. The 7B coder model fits comfortably in the 1080 Ti's 11 GB VRAM, and the bare-metal deployment minimizes latency for the orchestrator's fast-tactician workloads.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:55 PM EST.*
