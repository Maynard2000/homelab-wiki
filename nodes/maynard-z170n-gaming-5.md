# Node Deep-Dive: maynard-Z170N-Gaming-5

## Overview

**maynard-Z170N-Gaming-5** (`192.168.1.103`) is a bare-metal x86_64 inference node in the homelab. It serves as a **tier-1-fast-tactician** and **bare-metal-inference** worker, running a single primary service — `llama-server` — hosting the **qwen2.5-coder-7b** model on port **8080**. The node is registered, active, and shows **no drift** between defined intent and detected reality.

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

Both defined and detected roles match, confirming **zero drift** — the node is doing exactly what the operator intended.

---

## Services & Ports

### llama-server (Primary Service)

- **Port:** 8080
- **Model:** qwen2.5-coder-7b
- **State:** Running (detected) / Enabled (defined)
- **Unit:** Managed via systemd (referenced as `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`)

`llama-server` is the HTTP inference endpoint built on the llama.cpp framework. It loads the qwen2.5-coder-7b GGUF model into the GTX 1080 Ti's VRAM and exposes an OpenAI-compatible API on port 8080. This is the node's sole service — no containers, no additional daemons.

**What it does in plain English:** When the homelab's orchestration layer needs a fast code-generation or code-analysis response, it routes the request to this node. The 7B-parameter model is small enough to fit entirely in the 1080 Ti's 11 GB VRAM, enabling full GPU offload and low-latency token generation.

---

## How It's Deployed & Wired Together

### Infrastructure as Code (IaC) Registration

The node is declared in `profile_infra.yaml` within the `homelab-iac` repository. Its hardware profile lives in `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. Together these files form the **single source of truth** — the operator defines what should exist, and a discovery process confirms what actually exists.

### Data Flow

1. **Model storage** — The qwen2.5-coder-7b GGUF file resides on the Samsung 970 EVO Plus NVMe drive for fast sequential reads during model load.
2. **Inference serving** — `llama-server` loads the model into GPU VRAM at startup and listens on `0.0.0.0:8080` (or the node's LAN IP).
3. **Network path** — Requests arrive via the Qualcomm Atheros Killer E2400 GbE NIC (`enp9s0`) at 1000 Mb/s. The Intel Wireless 8260 (`wlp10s0`) is up as a fallback path.
4. **Orchestration** — The homelab's harness (4-phase state machine: PLAN → VALIDATE → EXECUTE → UPDATE_STATE) dispatches inference requests to this node based on its `tier-1-fast-tactician` role assignment.

### Drift Detection

The `profile_infra.yaml` tracks three states per node:

- **Defined** — Operator-authored intent (authoritative)
- **Detected** — Machine-observed reality (read-only, refreshed by discovery)
- **Future** — Planned work (excluded from drift calculations)

For maynard-Z170N-Gaming-5, `drift: none` — defined and detected states are in perfect alignment.

---

## Storage Layout

| Device | Model | Size | Type |
|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 1.8 TB | NVMe |
| `sda` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdb` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdc` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdd` | OCZ-Vector180 | 111.8 GB | SATA SSD |

The NVMe drive is the performance-critical device — it holds the OS and model files. The three 1.8 TB HDDs provide bulk rotational storage. The OCZ SSD likely serves as a boot or cache device.

---

## Upgrade Path

- **RAM:** Two empty DIMM slots (ChannelA-DIMM1, ChannelB-DIMM1). Max capacity is 64 GB. Adding matched DDR4-2133 modules would bring the node to 32–64 GB, useful if larger models are loaded with partial CPU offload.
- **GPU:** The GTX 1080 Ti (Pascal architecture, driver 580.196.07) is limited to 11 GB VRAM. A GPU swap would be the primary lever for running larger models, though power and physical constraints of the mini-ITX form factor apply.
- **Role expansion:** The `code-scout` future role suggests plans to dedicate this node more specifically to code analysis tasks, leveraging the qwen2.5-coder model's strengths.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The node's entire configuration is declared in YAML files (`profile_infra.yaml`, hardware YAML) rather than manually configured — enabling reproducibility and drift

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:51 PM EST.*
