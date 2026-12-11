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

## Services & Deployment

### llama-server (Primary Service)

The node runs a single service:

- **Service name:** `llama-server`
- **Port:** `8080`
- **State:** enabled (defined) / running (detected)
- **Loaded model:** `qwen2.5-coder-7b`
- **Systemd unit:** managed via a systemd service unit (referenced in `profile_infra.yaml` as `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`)

`llama-server` is the HTTP inference server from the llama.cpp project. It loads a GGUF-format model into GPU VRAM and exposes an OpenAI-compatible API on port 8080. Because this node runs **bare-metal** (no Docker), `llama-server` communicates directly with the GTX 1080 Ti's CUDA drivers, minimizing overhead and latency.

### How It's Wired Together

1. **Infrastructure as Code (IaC):** The node is declared in `homelab-iac/profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. This file is the single source of truth for what services should be running, on which ports, and in what state.
2. **Hardware inventory:** `homelab-iac/hardware/maynard-z170n-gaming-5.yaml` stores probed hardware facts (CPU, RAM slots, block devices, NICs, PCI devices). This is machine-generated data refreshed by discovery probes (last probed: 2026-12-08).
3. **Drift detection:** The `status.drift: none` field means the discovery process compared defined intent against detected reality and found them identical — the service is running, on the correct port, with the expected model.
4. **Ansible playbooks:** Playbooks in `homelab-iac/playbooks/` (e.g., `tune-agx-architect.yml`) deploy systemd unit files and tune node-specific configurations via `ansible.builtin.copy`.

### Data Flow

```
Client request → maynard:8080 (llama-server) → qwen2.5-coder-7b on GTX 1080 Ti → response
```

This node is a pure inference endpoint. It does not run a vector database (Qdrant) or RAG service — those live on `agx-orin`. The maynard node receives inference requests, runs the model, and returns completions.

---

## Network Interfaces

| Interface | State | Speed | Driver |
|---|---|---|---|
| `enp9s0` (Killer E2400) | up | 1000 Mb/s | `alx` |
| `wlp10s0` (Intel 8260) | up | n/a | `iwlwifi` |

The wired interface at 1 Gb/s is the primary path for inference traffic. The WiFi interface is up but likely serves as a fallback or management path.

---

## Storage Layout

| Device | Model | Size | Type |
|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 1.8 TB | NVMe |
| `sda`–`sdc` | Hitachi HUA723020ALA641 | 1.8 TB each | SATA HDD |
| `sdd` | OCZ-Vector180 | 111.8 GB | SATA SSD |

The NVMe drive is the fastest storage and is where the model weights live for quick loading into VRAM. The three HDDs provide bulk storage capacity.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The node's desired state is declared in YAML files (`profile_infra.yaml`), not configured by hand. Changes are version-controlled and reproducible. |
| **VRAM** | Video RAM | The GTX 1080 Ti's 11 GB VRAM determines which models fit on this node. The 7B model at quantized precision fits comfortably. |
| **GGUF** | GPT-Generated Unified Format | The model file format used by llama.cpp. It packages weights, tokenizer, and metadata into a single file loadable by `llama-server`. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's parallel computing platform. `llama-server` uses CUDA to offload model inference to the GPU. |
| **NIC** | Network Interface Card | The physical network hardware. This node has two: wired (primary) and wireless (fallback). |
| **GbE** | Gigabit Ethernet | The wired NIC's speed class — 1000 Mb/s, sufficient for inference API traffic. |
| **NVMe** | Non-Volatile Memory Express | A fast storage protocol over PCIe. The Samsung 970 EVO Plus loads model weights into VRAM much faster than SATA drives. |
| **

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:21 PM EST.*
