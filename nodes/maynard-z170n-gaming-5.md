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

### llama-server (port 8080)

The sole active service on this node is `llama-server`, managed as a **systemd** unit. It exposes an OpenAI-compatible API on port **8080** and currently has the **qwen2.5-coder-7b** model loaded.

- **Defined state:** `enabled` (starts on boot)
- **Detected state:** `running`
- **Loaded model:** `qwen2.5-coder-7b` on `:8080`

This is a **bare-metal** deployment — no Docker, no containers. The `llama-server` binary runs directly on the host, giving it full access to the GTX 1080 Ti's CUDA drivers and VRAM without the overhead of GPU passthrough or containerization layers.

---

## How It's Wired Together

### Infrastructure-as-Code Registration

The node is declared in `profile_infra.yaml` within the `homelab-iac` repository. Its hardware profile lives in `hardware/maynard-z170n-gaming-5.yaml`, which captures the full probed state (PCI devices, block devices, NIC lines, memory slots, CPU topology). This hardware YAML is machine-generated from live probes (last probed: **2026-12-08T00:36:27Z**) and serves as the ground truth for drift detection.

### Drift Detection

The homelab's state semantics define three layers:

- **Defined** — operator-authored intent (what *should* be running)
- **Detected** — machine-observed reality (what *is* running)
- **Future** — planned work (excluded from drift calculations)

For maynard-Z170N-Gaming-5, `defined` and `detected` both show `active` status with `llama-server` on port 8080. The drift field reads `none`.

### Network Identity

- **Primary interface:** `enp9s0` (Qualcomm Atheros Killer E2400) at 1000 Mb/s, MAC `1c:1b:0d:06:62:2b`
- **Fallback/wifi:** `wlp10s0` (Intel Wireless 8260), MAC `44:85:00:b0:4d:de`
- **IP:** `192.168.1.103`
- **SSH:** managed via inventory variables (`${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`)

### Data Flow

When other nodes (like `agx-orin`) need fast code-focused inference, they can route requests to `192.168.1.103:8080`. The `qwen2.5-coder-7b` model is optimized for code generation and analysis tasks, making this node the go-to for quick coding queries where the larger models on `agx-orin` (Qwen4-35B) would be overkill or slower to respond.

---

## Storage Layout

| Device | Model | Size | Type |
|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 1.8 TB | NVMe |
| `sda` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdb` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdc` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdd` | OCZ-Vector180 | 111.8 GB | SATA SSD |

The NVMe drive is the primary boot and model storage device. The three 1.8 TB HDDs provide bulk storage capacity, while the OCZ SSD likely serves as a secondary boot or cache device.

---

## Upgrade Path

- **RAM:** 2 of 4 DIMM slots are free. Installing two additional 8 GB DDR4-2133 modules would bring total memory to 32 GB. The board supports up to 64 GB.
- **GPU:** The GTX 1080 Ti (Pascal architecture, 11 GB VRAM) is aging but still capable for 7B models. A newer GPU with more VRAM would enable larger model inference.
- **BIOS:** Version F5 from 2016 is quite old; a BIOS update may improve hardware compatibility and security.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **VRAM** | Video Random-Access Memory | The 11 GB on the GTX 1080 Ti determines which model sizes can be loaded entirely on-GPU. 7B models fit comfortably; larger ones would require offloading to system RAM (

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:06 PM EST.*
