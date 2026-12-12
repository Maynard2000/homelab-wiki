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

## Services & Deployment

### What's Running

The node runs exactly one service:

- **`llama-server`** — A `llama.cpp`-based HTTP inference server exposing an OpenAI-compatible API on **port 8080**. It is currently serving the **qwen2.5-coder-7b** model (a 7-billion-parameter code-specialized LLM). The service is managed as a **systemd unit** (state: `enabled`), meaning it starts automatically on boot and is supervised by the system init manager.

### How It's Wired Together

1. **Infrastructure-as-Code (IaC) declaration**: The node's intent is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. This file specifies the node's hardware profile, roles, services (name, port, systemd unit), and expected state.

2. **Hardware discovery**: A separate YAML file (`maynard-z170n-gaming-5.yaml`) captures machine-observed reality — actual CPU, RAM slots, GPU, block devices, NICs, and PCI devices. This is refreshed by automated discovery probes (last probed: 2026-12-08).

3. **Drift detection**: The system compares `defined` (operator intent) against `detected` (observed reality). For this node, drift is `none` — the running `llama-server` on port 8080 with `qwen2.5-coder-7b` matches the declared intent exactly.

4. **Ansible playbooks**: Configuration management uses Ansible (`.yml` playbooks) to deploy systemd unit files and service configurations to nodes. The `llama-server` systemd unit is pushed to `/etc/systemd/system/` via `ansible.builtin.copy`.

5. **RAG integration**: The node's inference endpoint feeds into the broader homelab RAG pipeline. The `sync_rag` process (referenced in recent commits) keeps the vector database (Qdrant on `agx-orin`) updated with document embeddings, and `llama-server` instances across nodes serve as the LLM backbone for retrieval-augmented generation queries.

### Data Flow

```
User/Agent Query
  → raphael-rag (agx-orin:8002) — retrieves context from Qdrant
    → llama-server (maynard:8080) — generates response using qwen2.5-coder-7b
      → Response returned to caller
```

This node handles the **generation** step — it receives prompts (with or without retrieved context) and produces token-by-token completions. Its role as `tier-1-fast-tactician` means it's optimized for low-latency responses on smaller, faster models rather than deep reasoning on large models (that's `agx-orin`'s job with its 35B MoE model).

---

## Storage Layout

| Device | Model | Size | Type |
|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 1.8 TB | NVMe |
| `sda` | Hitachi HUA723020ALA641 | 1.8 TB | HDD (SATA) |
| `sdb` | Hitachi HUA723020ALA641 | 1.8 TB | HDD (SATA) |
| `sdc` | Hitachi HUA723020ALA641 | 1.8 TB | HDD (SATA) |
| `sdd` | OCZ-Vector180 | 112 GB | SSD (SATA) |

The NVMe drive is the primary boot/model storage — fast sequential reads mean the 7B model loads quickly into VRAM. The three 1.8 TB HDDs provide bulk storage capacity, likely used for model archives, datasets, or backups.

---

## Network Configuration

- **Primary interface**: `enp9s0` (Qualcomm Atheros Killer E2400) — 1000 Mb/s, MAC `1c:1b:0d:06:62:2b`, driver `alx`
- **Secondary interface**: `wlp10s0` (Intel Wireless 8260) — up, MAC `44:85:00:b0:4d:de`, driver `iwlwifi`

The wired connection at 1 Gb/s is the production path for inference traffic. WiFi is available as a fallback or management interface.

---

## Key Observations

- **No containerization**: This is a `bare-metal-inference` node — `llama-server` runs directly on the host OS, not inside Docker or another container runtime. This eliminates container overhead and simplifies GPU access.
- **Single-model focus**: Only one model is loaded (`qwen2.5-coder-7b`), keeping VRAM usage well within the 11 GB budget and leaving headroom for context windows.
- **Upgrade path**: Two empty DIMM slots allow RAM expansion to 32–64 GB if needed

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:00 PM EST.*
