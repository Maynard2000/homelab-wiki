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

The node's sole defined and detected service is **llama-server**, a llama.cpp-based inference server.

- **Port:** 8080
- **Unit:** managed via systemd (unit name resolved from inventory variable `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`)
- **State:** enabled, running
- **Loaded model:** `qwen2.5-coder-7b` on `:8080`

This is a **bare-metal** deployment — no Docker containerization. The service runs directly on the host, giving it full access to the GTX 1080 Ti's CUDA drivers and the full 11 GB VRAM budget. The `qwen2.5-coder-7b` model is a 7-billion-parameter code-focused LLM, well-suited to the node's planned `code-scout` future role.

**Data flow:** Requests arrive at `192.168.1.103:8080` over the wired GbE interface (`enp9s0`). The orchestrator routes inference tasks to this endpoint based on the node's `tier-1-fast-tactician` role designation.

---

## Node Status & Drift

| Field | Value |
|---|---|
| **Defined** | active |
| **Detected** | active |
| **Drift** | none |

The node's defined intent and detected reality are in sync. The service discovery confirms `llama-server` is running on port 8080 with the expected `qwen2.5-coder-7b` model loaded — matching the `profile_infra.yaml` declaration exactly.

---

## Storage Layout

| Device | Model | Size | Type |
|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 1.8 TB | NVMe |
| `sda` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdb` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdc` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdd` | OCZ-Vector180 | 111.8 GB | SATA SSD |

The NVMe drive is the primary boot/model storage. The three 1.8 TB HDDs provide bulk storage capacity. The older OCZ SSD likely serves as a secondary boot or cache device.

---

## Network Interfaces

- **`enp9s0`** — Qualcomm Atheros Killer E2400 GbE, state up, 1000 Mb/s, MAC `1c:1b:0d:06:62:2b`, driver `alx`. This is the primary wired interface used for homelab traffic and inference requests.
- **`wlp10s0`** — Intel Wireless 8260, state up, driver `iwlwifi`. Available as a wireless fallback or management interface.

---

## How It Fits in the Homelab

This node is one of three registered inference nodes in the cluster:

| Node | IP | Role |
|---|---|---|
| `maynard-Z170N-Gaming-5` | `192.168.1.103` | tier-1-fast-tactician |
| `agx-orin` | `192.168.1.117` | tier-2-deep-strategist |
| `orin-nano` | *(see inventory)* | edge worker |

The orchestrator dispatches tasks based on tier assignment. `maynard-Z170N-Gaming-5` handles **tier-1** (fast, latency-sensitive) requests — its GTX 1080 Ti and the compact 7B coder model deliver quick responses for code-related tasks, while the larger `agx-orin` node handles deeper strategic workloads with a 35B model.

---

## Key Takeaways

1. **Single-purpose, well-configured node** — one service, one model, zero drift.
2. **Bare-metal deployment** maximizes GPU utilization without container overhead.
3. **RAM is the upgrade path** — 2 of 4 DIMM slots are free, supporting up to 64 GB total if larger models are considered in the future.
4. **Planned `code-scout` role** aligns with the currently loaded `qwen2.5-coder-7b` model, suggesting this node will take on code analysis duties as the homelab evolves.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:36 AM EST.*
