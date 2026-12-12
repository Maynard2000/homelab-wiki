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

Both defined and detected roles match, confirming **zero drift**. The `code-scout` future role is excluded from drift calculations per the `profile_infra.yaml` state semantics.

---

## Service: llama-server

The node runs exactly one service:

- **Name:** `llama-server`
- **Port:** `8080`
- **State:** enabled (defined) / running (detected)
- **Model:** `qwen2.5-coder-7b`
- **Loaded model mapping:** `:8080 → qwen2.5-coder-7b`

`llama-server` is the HTTP inference endpoint built on the llama.cpp framework. It exposes an OpenAI-compatible API on port 8080, allowing other homelab components (such as the RAG pipeline on `agx-orin`) to send prompts and receive completions. The `qwen2.5-coder-7b` model is a 7-billion-parameter code-focused LLM, chosen to fit within the GTX 1080 Ti's 11 GB VRAM budget while delivering fast, low-latency responses — hence the `tier-1-fast-tactician` role.

### How It's Wired

- The service is managed as a **systemd unit** (referenced via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` in the IaC profile).
- It runs **bare-metal** — no Docker or container wrapper — which eliminates containerization overhead and maximizes GPU memory availability.
- The node communicates over the wired GbE interface (`enp9s0`) at `192.168.1.103`.
- Other nodes (e.g., `agx-orin` at its own endpoint) can reach this node's inference API at `192.168.1.103:8080`.

---

## Infrastructure-as-Code Integration

This node is fully declared in the homelab's IaC repository (`~/homelab-iac`):

- **Hardware profile:** `homelab-iac/hardware/maynard-z170n-gaming-5.yaml` — captures probed hardware facts (last probed 2026-12-08).
- **Service/role profile:** `homelab-iac/profile_infra.yaml` — declares defined intent (roles, services, ports) and records detected reality for drift comparison.
- **Inventory source:** `~/homelab-iac/inventory.json` — referenced via `${INVENTORY.*}` variable interpolation for IP, SSH port, FQDN, RAM, OS, init system, and Docker status.

The drift detection mechanism compares `defined` (operator-authored intent) against `detected` (machine-observed reality). For maynard, both match perfectly: `drift: none`.

---

## Storage Layout

| Device | Model | Size | Type |
|---|---|---|---|
| `nvme0n1` | Samsung 970 EVO Plus | 1.8 TB | NVMe |
| `sda` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdb` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdc` | Hitachi HUA723020ALA641 | 1.8 TB | SATA HDD |
| `sdd` | OCZ-Vector180 | 111.8 GB | SATA SSD |

The NVMe drive is the primary boot/model storage. The three 1.8 TB HDDs provide bulk rotational storage. The OCZ SSD likely serves as a secondary boot or cache device.

---

## Network Configuration

- **Primary:** `enp9s0` — Qualcomm Atheros Killer E2400, state up, 1000 Mb/s, MAC `1c:1b:0d:06:62:2b`, driver `alx`
- **Secondary:** `wlp10s0` — Intel Wireless 8260, state up, driver `iwlwifi`

The wired connection is the production path for inference traffic. WiFi is available as a fallback or management interface.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The node's entire config (roles, services, hardware) is declared in YAML files in `~/homelab-iac`, enabling version-controlled, reproducible infrastructure management. |
| **LLM** | Large Language Model | The `qwen2.5-coder-7b` model served by llama-server is a 7B-parameter LLM specialized for code tasks. |
| **VRAM** | Video Random-Access Memory | The GTX 1080 Ti's 11 GB VRAM is the hard constraint determining which model sizes can run on this node. |
| **NVMe** | Non-Volatile Memory Express | The Samsung 970 EVO Plus uses the NVMe protocol for fast sequential

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:47 AM EST.*
