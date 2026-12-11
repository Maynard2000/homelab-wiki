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

The node runs exactly one service:

- **Name:** `llama-server`
- **Port:** `8080`
- **Model:** `qwen2.5-coder-7b`
- **State:** enabled (defined), running (detected)
- **Unit:** managed via systemd (unit name templated from inventory: `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`)

`llama-server` is the HTTP inference server from the llama.cpp project. It exposes an OpenAI-compatible API on port 8080, allowing other homelab components (the harness, RAG pipeline, or direct API calls) to send prompts and receive completions. The `qwen2.5-coder-7b` model is a 7-billion-parameter code-focused LLM — well-suited for the node's planned `code-scout` role and its current tier-1-fast-tactician duties.

### What's NOT on this node

Unlike `agx-orin`, which runs `qdrant` (port 6333) and `raphael-rag` (port 8002) alongside its own `llama-server`, maynard runs **only** the inference server. Vector storage and RAG orchestration live elsewhere in the cluster.

---

## Deployment & Wiring

### How It's Configured

The node's entire configuration is declared in two places within the `homelab-iac` repository:

1. **`profile_infra.yaml`** — the master infrastructure profile. Defines the node's registered status, endpoint, hardware specs, roles, services, and drift state. All values use `${INVENTORY.*}` variable references resolved from `inventory.json`.

2. **`hardware/maynard-z170n-gaming-5.yaml`** — the hardware discovery snapshot. Contains probed facts: PCI devices, block devices, NIC details, memory slot layout, CPU topology, and GPU info. Last probed: **2026-12-08T00:36:27Z**.

### Data Flow

```
Client/Harness → :8080 (llama-server) → qwen2.5-coder-7b on GPU
```

The node sits behind the standard SSH endpoint (port templated from inventory). Ansible playbooks in `homelab-iac/playbooks/` manage systemd unit files — the pattern visible in `tune-agx-architect.yml` shows `ansible.builtin.copy` deploying systemd unit files to `/etc/systemd/system/`. The same pattern applies here: the `llama-server.service` unit is deployed via playbook, enabled, and started.

### Drift Monitoring

The `status` block tracks three dimensions:

- **defined:** `active` — what the operator intends
- **detected:** `active` — what discovery found
- **drift:** `none` — perfect alignment

The `loaded_models` field confirms `:8080 -> qwen2.5-coder-7b` is actively loaded in VRAM.

---

## Storage Layout

| Device | Model | Size | Type |
|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 1.8 TB | NVMe |
| `sda` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdb` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdc` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdd` | OCZ-Vector180 | 111.8 GB | SATA SSD |

The NVMe drive is the primary boot/model store. The three 1.8 TB HDDs provide bulk rotational storage. The OCZ SSD is a smaller SATA drive, likely repurposed from an older build.

---

## Network

- **Primary:** `enp9s0` — Qualcomm Atheros Killer E2400, 1000 Mb/s, MAC `1c:1b:0d:06:62:2b`, driver `alx`
- **Secondary:** `wlp10s0` — Intel Wireless 8260, MAC `44:85:00:b0:4d:de`, driver `iwlwifi`

Both interfaces are up. The wired connection is the production path at 1 Gb/s.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **VRAM** | Video Random-Access Memory | The 11 GB on the GTX 1080 Ti determines which models fit entirely on GPU — the 7B model needs ~4–5 GB quantized, leaving head

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:48 AM EST.*
