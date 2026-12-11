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

Both defined and detected roles match — **zero drift**. The `code-scout` role is listed under `future` and is excluded from drift calculations per the `state_semantics` in `profile_infra.yaml`.

---

## Services

### llama-server (Primary)

| Attribute | Value |
|---|---|
| **Port** | 8080 |
| **State** | Running (detected) / Enabled (defined) |
| **Model** | `qwen2.5-coder-7b` |
| **Unit** | Referenced via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` |

`llama-server` is the sole service on this node. It exposes an OpenAI-compatible HTTP API on port 8080, serving the **qwen2.5-coder-7b** model — a 7-billion-parameter code-focused LLM. This is the model that powers fast, tactical code generation and analysis tasks routed to this node by the orchestrator.

The service is defined in `profile_infra.yaml` with `state: enabled` and detected as `running` with the model loaded at `:8080 -> qwen2.5-coder-7b`. The loaded-models status confirms the model is resident in VRAM and ready to serve requests.

---

## How It's Wired Together

### Infrastructure-as-Code Registration

This node is registered in `profile_infra.yaml` under the `nodes.maynard-Z170N-Gaming-5` key. The registration captures:

- **Endpoint**: IP address, SSH port, and FQDN (resolved from inventory variables)
- **Hardware specs**: CPU, architecture, accelerator, OS, init system, Docker availability
- **Roles**: Defined (intent), detected (reality), and future (planned)
- **Services**: Defined service specs and detected runtime state
- **Status**: Active with `drift: none`

### Hardware Inventory

The file `homelab-iac/hardware/maynard-z170n-gaming-5.yaml` stores the probed hardware snapshot (last probed `2026-12-08T00:36:27Z`). This includes:

- Full memory slot map (4 slots, 2 populated, 2 free)
- CPU topology (8 logical CPUs, NUMA node 0)
- GPU details (GTX 1080 Ti at 1987 MHz core, 5505 MHz memory, driver 580.196.07)
- Block devices (3× 1.8 TB HDDs, 1× 112 GB SSD, 1× 2 TB NVMe)
- Network interfaces (wired `enp9s0` at 1000 Mb/s, wifi `wlp10s0` up)
- PCI device list (SATA, VGA, Ethernet, WiFi, NVMe controllers)

### Network Identity

- **Primary interface**: `enp9s0` (Qualcomm Atheros Killer E2400), MAC `1c:1b:0d:06:62:2b`, driver `alx`, 1000 Mb/s
- **Fallback interface**: `wlp10s0` (Intel Wireless 8260), MAC `44:85:00:b0:4d:de`, driver `iwlwifi`
- **IP**: `192.168.1.103`

### Data Flow

1. The orchestrator routes inference requests to `192.168.1.103:8080`
2. `llama-server` processes them using the qwen2.5-coder-7b model loaded in the GTX 1080 Ti's VRAM
3. Responses return via the same HTTP endpoint
4. The node's role as `tier-1-fast-tactician` means it handles latency-sensitive, smaller-model tasks — complementing the larger `agx-orin` node which runs a 35B MoE model

### Deployment Model

This is a **bare-metal** deployment — no containers, no orchestration overlay. The `llama-server` process runs directly on the host, managed as a systemd service (unit name referenced via inventory variable). The Ansible playbooks in `homelab-iac/playbooks/` handle systemd unit configuration and service tuning across the fleet.

---

## Storage Layout

| Device | Model | Size | Type |
|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 1.8 TB | NVMe |
| `sda` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdb` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdc` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdd` | OCZ-Vector 180 | 112 GB | SATA SSD |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:18 AM EST.*
