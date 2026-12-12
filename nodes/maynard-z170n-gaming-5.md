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

Both defined and detected roles match, confirming **zero drift** — the node is doing exactly what the operator intends.

---

## Services

### llama-server (Primary Service)

The sole running service on this node is **llama-server**, the HTTP inference server from the llama.cpp project.

- **Port:** `8080`
- **Model:** `qwen2.5-coder-7b`
- **State:** enabled (systemd) and running (detected)
- **Unit:** managed via a systemd unit file (referenced in `profile_infra.yaml` as `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`)

**What it does in plain English:** `llama-server` loads a quantized large language model into GPU VRAM and exposes an OpenAI-compatible HTTP API on port 8080. Other nodes in the homelab (or the orchestrator) send prompts to this endpoint and receive generated completions. Because this node runs the **qwen2.5-coder-7b** model — a 7-billion-parameter model fine-tuned for code tasks — it's optimized for fast, code-focused inference rather than deep reasoning.

### Data Flow

1. **Model storage:** The qwen2.5-coder-7b GGUF model file resides on the Samsung 970 EVO Plus NVMe drive for fast I/O during load.
2. **GPU inference:** At startup, `llama-server` loads model weights into the GTX 1080 Ti's 11 GB VRAM. The 7B model at typical quantization (Q4/Q5) fits comfortably within this budget.
3. **API serving:** Incoming requests arrive on port 8080 via the wired GbE interface (`enp9s0`). The server processes them using GPU-accelerated matrix operations.
4. **Integration:** The homelab's RAG pipeline (running on `agx-orin`) can route code-related queries to this node's endpoint for fast, specialized responses.

---

## Deployment & Configuration

### Infrastructure as Code (IaC)

This node is fully described in two key files within the `homelab-iac` repository:

- **`profile_infra.yaml`** — Declares the node's identity, roles, services, and expected state. The `defined` block is operator-authored intent; the `detected` block is machine-observed reality refreshed by discovery.
- **`hardware/maynard-z170n-gaming-5.yaml`** — Contains probed hardware facts (last probed 2026-12-08T00:36:27Z), including full PCI device listings, block devices, NIC details, memory slot population, and CPU topology.

### Drift Detection

The `profile_infra.yaml` status block tracks three dimensions:

- **defined:** active
- **detected:** active
- **drift:** none

This means the discovery process has confirmed that the running services, loaded model, and port bindings match the declared intent exactly.

### Network Configuration

- **Primary interface:** `enp9s0` (Qualcomm Atheros Killer E2400) — state up, 1000 Mb/s, MAC `1c:1b:0d:06:62:2b`, driver `alx`
- **Fallback interface:** `wlp10s0` (Intel Wireless 8260) — state up, driver `iwlwifi`, MAC `44:85:00:b0:4d:de`

The wired connection is the production path. The wifi interface is up but serves as a backup or management fallback.

---

## Storage Layout

| Device | Model | Size | Type |
|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 1.8 TB | NVMe |
| `sda` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdb` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdc` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdd` | OCZ-Vector180 | 111.8 GB | SATA SSD |

The NVMe drive is the performance-critical device — it hosts the OS and model files. The three 1.8 TB HDDs provide bulk storage capacity. The OCZ SSD is a smaller, older drive likely used for boot or swap.

---

## Why This Node Matters

This node fills a specific niche in the homelab's inference architecture: **speed over depth**. While the `agx-orin` node runs a larger 35B-parameter model for deep strategic reasoning, maynard handles quick code-focused tasks where latency matters more than raw capability. The GTX 1080 Ti, despite being a 2017-era GPU, remains viable for 7B models thanks to its 11 GB VRAM — a generous allocation that was ahead of its time.

The `code-scout` role (currently in `future

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:09 PM EST.*
