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
- **Model:** `qwen2.5-coder-7b` — a 7-billion-parameter code-specialized model
- **State:** Running (detected and confirmed active)
- **Unit:** Managed via systemd (unit name defined in inventory variables)
- **VRAM fit:** The 7B model fits comfortably within the GTX 1080 Ti's 11,264 MiB VRAM, enabling full GPU offload with no CPU fallback needed for inference

The service is defined as `enabled` in the IaC profile, meaning it starts automatically on boot. Discovery confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

---

## Network & Connectivity

| Interface | Role | Details |
|---|---|---|
| `enp9s0` | Primary (wired) | Killer E2400 GbE, 1000 Mb/s, MAC `1c:1b:0d:06:62:2b` |
| `wlp10s0` | Secondary (wireless) | Intel Wireless 8260, MAC `44:85:00:b0:4d:de` |

The node is reachable at **192.168.1.103** over SSH (port 22) and serves inference traffic on **port 8080**.

---

## Storage Layout

| Device | Model | Size | Type |
|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 2 TB | NVMe |
| `sda` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdb` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdc` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdd` | OCZ-Vector180 | 112 GB | SATA SSD |

The NVMe drive is the likely home for model weights and the OS, given its speed. The three 1.8 TB HDDs provide bulk rotational storage (~5.4 TB total). The older OCZ SSD may serve as a boot or scratch device.

---

## Drift & Status

| Field | Value |
|---|---|
| **Defined** | active |
| **Detected** | active |
| **Drift** | none |

The node's defined intent and detected reality are in sync. The `llama-server` service is both declared in IaC and confirmed running by discovery. No configuration drift exists.

---

## How It Fits the Homelab

This node occupies the **tier-1-fast-tactician** slot — the fast, low-latency inference tier. Compared to the **agx-orin** (`192.168.1.117`), which runs a larger 35B MoE model as a tier-2-deep-strategist, maynard handles quicker, lighter workloads. The `code-scout` role is planned for future activation, which would leverage the `qwen2.5-coder-7b` model for code analysis tasks in the orchestrator's tool-calling pipeline.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:42 AM EST.*
