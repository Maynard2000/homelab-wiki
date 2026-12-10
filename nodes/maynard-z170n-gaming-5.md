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

### llama-server (Primary)

| Attribute | Value |
|---|---|
| **Port** | `8080` |
| **Model** | `qwen2.5-coder-7b` |
| **State** | Running (detected) / Enabled (defined) |
| **Unit** | Managed via systemd (unit name from inventory) |

**What it does:** `llama-server` is the HTTP inference endpoint. It loads the `qwen2.5-coder-7b` GGUF model into the GTX 1080 Ti's VRAM and exposes an OpenAI-compatible API on port 8080. Other nodes and the orchestrator send prompts here and receive completions back.

**Data flow:**

- Inbound: HTTP requests on `:8080` from the homelab orchestrator or peer nodes
- GPU: Model weights reside in VRAM (11 GB card fits the 7B coder model comfortably)
- Storage: Model file served from the Samsung 970 EVO Plus NVMe for fast load times

---

## Network & Connectivity

| Interface | State | Speed | Driver |
|---|---|---|---|
| `enp9s0` (Killer E2400) | Up | 1000 Mb/s | `alx` |
| `wlp10s0` (Intel 8260) | Up | n/a | `iwlwifi` |

The wired interface is the primary path. SSH access is available on the node's standard SSH port (defined in inventory). The node is reachable at `192.168.1.103`.

---

## Storage Layout

| Device | Model | Size | Type |
|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 1.8 TB | NVMe |
| `sda` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdb` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdc` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdd` | OCZ-Vector180 | 111.8 GB | SATA SSD |

The NVMe drive is the performance-critical disk — it holds the OS and model files. The three 1.8 TB HDDs provide bulk rotational storage. The OCZ SSD is a smaller SATA drive likely used for boot or swap.

---

## Deployment & Wiring

### How It's Configured

The node's intent is declared in **`profile_infra.yaml`** within the `homelab-iac` repository. This file specifies:

- **Roles** (defined, detected, future)
- **Services** (name, port, systemd unit, state)
- **Hardware specs** (CPU, accelerator, memory)
- **Status** (active/inactive, drift calculation)

The node's hardware profile is captured in **`maynard-z170n-gaming-5.yaml`**, which records probed hardware facts (DMI, lscpu, lspci, lsblk, ip) as of the last discovery run (`2026-12-08T00:36:27Z`).

### Drift Detection

The homelab's discovery pipeline compares:

1. **Defined** (from `profile_infra.yaml`) — what the operator wants
2. **Detected** (from live probing) — what's actually running

For maynard, both sides agree: `llama-server` on `:8080` serving `qwen2.5-coder-7b`. Drift is **none**.

### Recent Infrastructure Changes

Recent commits to the homelab-iac repo show ongoing hardening:

- `reset_sandbox` tool added for immutable overlayroot resets
- Task heartbeat hang-watchdog (180s) wired into the ticket engine
- Telemetry metadata cleanup (node renames)

These changes affect the orchestration layer that dispatches work to this node but don't alter the node's own service configuration.

---

## Summary

`maynard-Z170N-Gaming-5` is a focused, single-purpose inference node. Its GTX 1080 Ti runs a 7B coder model at low latency, making it the go-to for fast tactical code completions. The node is healthy, drift-free, and managed declaratively through the homelab-iac inventory system.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:35 AM EST.*
