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

## Services

### llama-server (Primary)

The sole running service on this node is **llama-server**, the HTTP inference server from the llama.cpp project.

- **Port:** 8080
- **Model:** `qwen2.5-coder-7b` — a 7-billion-parameter code-focused language model
- **State:** Running (detected) / Enabled (defined)
- **Systemd unit:** Referenced via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` in `profile_infra.yaml`

The loaded model is confirmed in the status block: `:8080 -> qwen2.5-coder-7b`. This means any request to `http://192.168.1.103:8080` hits the llama-server API endpoint and receives completions from the qwen2.5-coder-7b model.

### Why This Model on This Node

The qwen2.5-coder-7b model is a good fit for the GTX 1080 Ti's 11 GB VRAM budget. A 7B-parameter model at quantized precision fits comfortably within that memory envelope, leaving headroom for the KV-cache (the GPU memory used to store attention key/value pairs during generation). The `code-scout` future role suggests this node may eventually specialize in code analysis tasks, which aligns with the coder-tuned model already deployed.

---

## How It's Wired Together

### Infrastructure-as-Code Registration

This node is declared in two key files within the `homelab-iac` repository:

1. **`profile_infra.yaml`** — The master node registry. It defines the node's roles, services, hardware specs, and drift status. The `defined` block is operator-authored intent; the `detected` block is machine-observed reality refreshed by discovery. When these diverge, drift is flagged.

2. **`hardware/maynard-z170n-gaming-5.yaml`** — The hardware probe snapshot. This file captures low-level system data (PCI devices, block devices, NIC details, memory slot layout, CPU topology) from a discovery run timestamped `2026-12-08T00:36:27Z`. It serves as the ground truth for hardware inventory.

### Network Topology

The node communicates over its wired GbE interface (`enp9s0`) at 1000 Mb/s. The wifi interface (`wlp10s0`) is also up but the wired connection is the primary path for homelab traffic. The node exposes its inference API on port 8080, which other nodes (such as `agx-orin` at its own `:8080`) can reach over the LAN.

### Drift Detection

The `profile_infra.yaml` status block shows:

- **Defined:** active
- **Detected:** active
- **Drift:** none

This means the discovery process has verified that the node's actual state matches the declared intent. If `llama-server` were to stop or the model changed, the `detected` block would diverge and drift would be flagged.

### Relationship to Other Nodes

In the broader homelab, `agx-orin` runs a larger model (Qwen4-35B-A3B) and hosts additional services like `qdrant` (vector database on port 6333) and `raphael-rag` (RAG service on port 8002). The maynard node complements this by providing fast, lightweight inference — the "tier-1-fast-tactician" role — handling latency-sensitive requests that don't need the heavier model.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **NIC** | Network Interface Card | The Killer E2400 GbE NIC provides the wired 1 Gb/s connection used for all homelab traffic |
| **VRAM** | Video RAM | The 11 GB VRAM on the GTX 1080 Ti is the hard constraint determining which models fit on this node |
| **KV-cache** | Key-Value Cache | GPU memory allocated to store attention key/value tensors during LLM generation; competes with model weights for VRAM |
| **IaC** | Infrastructure as Code | The `homelab-iac` repo declares this node's intent in YAML, enabling automated drift detection |
| **GbE** | Gigabit Ethernet | The 1000 Mb/s wired link speed on `enp9s0` |
| **NUMA** | Non-Uniform Memory Access | The CPU shows a single NUMA node (node0, CPUs 0-7), meaning all memory access is uniform — no cross-socket latency penalties |
| **AHCI** | Advanced Host Controller Interface | The SATA controller operates in AHCI mode, enabling full feature support for the attached drives |
| **PCI** | Peripheral Component Interconnect | The bus standard connecting the GPU, NICs, and NVMe controller to the CPU |
| **Drift**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:20 AM EST.*
