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
| **Port** | 8080 |
| **Model** | qwen2.5-coder-7b |
| **State** | Running (detected) / Enabled (defined) |
| **Unit** | Referenced via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` |

**What it does:** `llama-server` is an HTTP server built on `llama.cpp` that exposes an OpenAI-compatible API for text generation. It loads the **qwen2.5-coder-7b** model — a 7-billion-parameter code-focused LLM — into the GTX 1080 Ti's VRAM and serves completions, chat, and fill-in-the-middle requests. This is the node's sole workload.

**How it's wired:**

- The systemd unit (name resolved from the homelab-iac inventory variable) starts `llama-server` at boot with `state: enabled`.
- It binds to port **8080** on the node's primary interface (`enp9s0` at 192.168.1.103).
- The model file (`qwen2.5-coder-7b`) is loaded from local storage — likely the Samsung 970 EVO Plus NVMe for fast mmap access.
- No Docker involvement — this is a **bare-metal** deployment, consistent with the `bare-metal-inference` role.

---

## Deployment & Configuration

### Infrastructure-as-Code

The node is fully described in two canonical files:

- **`profile_infra.yaml`** — Declares the node's roles, services, and status within the homelab-iac repo. The service definition uses inventory variables for port and unit name, keeping the profile DRY.
- **`maynard-z170n-gaming-5.yaml`** — A hardware probe snapshot (probed 2026-12-08) capturing the full system inventory: CPU topology, memory slots, block devices, NICs, and PCI devices. This is the ground truth for hardware drift detection.

### Drift Detection

The status block in `profile_infra.yaml` tracks three states:

- **Defined:** `active` — what the operator intends.
- **Detected:** `active` — what discovery found on the machine.
- **Drift:** `none` — perfect alignment.

The `loaded_models` field confirms `:8080 -> qwen2.5-coder-7b`, meaning the model is actively resident in memory and serving.

### Network Identity

| Attribute | Value |
|---|---|
| **IP** | 192.168.1.103 |
| **SSH** | Standard port (from inventory) |
| **Primary NIC** | `enp9s0` (Killer E2400, 1 Gb/s) |
| **Fallback NIC** | `wlp10s0` (Intel 8260, WiFi) |

The node is reachable over the local LAN at `192.168.1.103:8080` for inference requests. The wired connection at 1 Gb/s is the primary path; WiFi is up as a fallback.

---

## Recent Context

Recent commits in the homelab-iac repo show active work on **sandbox tooling** (`reset_sandbox` for immutable overlayroot resets), **tool hardening** (fence/think stripping, syntax retry), and **telemetry cleanup** (renaming `pi4-worker-01` to `worker-01`). These changes affect the orchestration layer that dispatches tasks to nodes like maynard, but the node's own configuration and service state remain stable.

---

## Summary

maynard-Z170N-Gaming-5 is a focused, single-purpose inference node. Its GTX 1080 Ti runs qwen2.5-coder-7b via llama-server on port 8080, fully managed through homelab-iac with zero drift. The hardware is well-suited for its role — fast NVMe storage for model loading, 16 GB RAM for context, and gigabit Ethernet for low-latency API access. The planned `code-scout` role suggests future expansion into more autonomous code-analysis workflows.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:55 AM EST.*
