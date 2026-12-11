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

Both defined and detected roles match exactly — **zero drift**. The `code-scout` role is listed under `future` and is excluded from drift calculations per the `state_semantics` in `profile_infra.yaml`.

---

## Services

### llama-server (Primary)

| Attribute | Value |
|---|---|
| **Port** | `8080` |
| **Model** | `qwen2.5-coder-7b` |
| **State** | Running (detected) / Enabled (defined) |
| **Unit** | Referenced via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` |

`llama-server` is the node's sole service. It exposes an OpenAI-compatible HTTP API on port 8080, serving the **qwen2.5-coder-7b** model — a 7-billion-parameter code-focused LLM from the Qwen2.5 family. This model is well-suited to the node's role as a fast tactician: it's small enough to fit comfortably within the GTX 1080 Ti's 11 GB VRAM, enabling full GPU offload with room for KV-cache.

The service is managed as a **systemd unit** (the unit name is templated in the inventory). It is set to `enabled`, meaning it starts automatically on boot. The detected state confirms it is currently `running` and actively serving the qwen2.5-coder-7b model.

---

## How It's Wired Together

### Deployment Model

This node runs **bare-metal** — no Docker, no containers. The `llama-server` binary runs directly on the host OS, managed by systemd. This is intentional: for a single-purpose inference node, bare-metal eliminates container overhead and simplifies GPU driver/CUDA stack management.

### Network Topology

- **Primary interface**: `enp9s0` (Qualcomm Atheros Killer E2400) at 1000 Mb/s, MAC `1c:1b:0d:06:62:2b`
- **Fallback interface**: `wlp10s0` (Intel Wireless 8260), MAC `44:85:00:b0:4d:de`
- **IP**: `192.168.1.103`
- **SSH**: Standard port (templated in inventory)

The node is reachable on the local network at `192.168.1.103:8080` for inference requests. Other nodes in the homelab (such as `agx-orin`) can route requests to it for fast, code-focused completions.

### Infrastructure as Code (IaC) Integration

The node is fully declared in two key files:

1. **`profile_infra.yaml`** — The master infrastructure profile. Defines the node's roles, services, expected state, and drift status. The `defined` block represents operator-authored intent; the `detected` block is machine-observed reality refreshed by discovery.

2. **`hardware/maynard-z170n-gaming-5.yaml`** — The hardware inventory file. Contains probed hardware specs (last probed `2026-12-08T00:36:27Z`), including CPU topology, memory slot details, block devices, NIC info, and PCI device enumeration.

### Data Flow

```
Client Request → 192.168.1.103:8080 → llama-server → qwen2.5-coder-7b (GPU)
```

Requests arrive via HTTP on port 8080. The model runs on the GTX 1080 Ti with full VRAM residency. The Samsung 970 EVO Plus NVMe holds the model weights, enabling fast load times at startup.

### Storage Layout

| Device | Model | Size | Type |
|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 1.8 TB | NVMe |
| `sda` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdb` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdc` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdd` | OCZ-Vector180 | 111.8 GB | SATA SSD |

The NVMe drive is the primary storage for the OS and model weights. The three 1.8 TB HDDs provide bulk storage capacity. The OCZ-Vector 180 GB SSD likely serves as the boot or secondary OS drive.

---

## Drift Status

| Field | Defined | Detected | Drift |
|---|---|---|---|
| **Status** | active | active | none |
| **Roles** | tier-1-fast-tactician, bare-metal-inference | tier-1-fast-tactician, bare-metal-inference | none |
| **Services** | llama-server

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:03 AM EST.*
