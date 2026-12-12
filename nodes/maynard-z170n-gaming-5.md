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

## What Is Installed & Configured

### Primary Service: `llama-server`

The node runs a single service:

- **Service name:** `llama-server`
- **Port:** `8080`
- **State:** enabled (systemd) and running (detected)
- **Model loaded:** `qwen2.5-coder-7b` on `:8080`
- **Systemd unit:** defined via inventory variable `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`

`llama-server` is the HTTP inference server from the llama.cpp project. It loads a GGUF-format model into GPU VRAM and exposes an OpenAI-compatible REST API (chat completions, embeddings, etc.) on port 8080. Because this node is a **bare-metal-inference** worker, the service runs directly on the host — no Docker, no containers.

### What This Node Does in the Homelab

As a **tier-1-fast-tactician**, maynard handles quick, latency-sensitive inference tasks. The `qwen2.5-coder-7b` model is a code-focused 7-billion-parameter model that fits comfortably within the GTX 1080 Ti's 11 GB VRAM budget. This contrasts with the heavier `agx-orin` node, which runs a 35B MoE model (`Qwen4-35B-A3B`) for deeper strategic reasoning.

The planned `code-scout` future role suggests this node may expand into dedicated code analysis or scouting workflows, leveraging the coder-specialized model already loaded.

---

## How It Is Deployed & Wired Together

### Infrastructure as Code (IaC) Registration

This node is declared in two canonical files within the `homelab-iac` repository:

1. **`profile_infra.yaml`** — The master node registry. It defines the node's endpoint (IP, SSH port, FQDN), hardware specs, roles (defined/detected/future), services, and drift status. The `defined` state represents operator-authored intent; `detected` is machine-observed reality refreshed by discovery probes.

2. **`hardware/maynard-z170n-gaming-5.yaml`** — The hardware probe snapshot. This file captures low-level system data: PCI devices, block devices, NIC details, CPU topology, GPU info, and memory slot layout. It was last probed on **2026-12-08T00:36:27Z**.

### Network & Connectivity

- **Primary interface:** `enp9s0` (Qualcomm Atheros Killer E2400) at 1000 Mb/s, MAC `1c:1b:0d:06:62:2b`, driver `alx`
- **Fallback interface:** `wlp10s0` (Intel Wireless 8260), driver `iwlwifi`
- **IP address:** `192.168.1.103`
- **Inference endpoint:** `192.168.1.103:8080`

### Data Flow

```
Client / Orchestrator
        │
        ▼
  maynard:8080 (llama-server)
        │
        ▼
  qwen2.5-coder-7b (GGUF, GPU-resident)
        │
        ▼
  GTX 1080 Ti (11 GB VRAM)
```

Requests arrive at port 8080, `llama-server` routes them to the loaded model, and inference runs entirely on the GPU. Model weights are stored on the Samsung 970 EVO Plus NVMe for fast load times.

### Drift Monitoring

The `profile_infra.yaml` status block tracks drift:

- **Defined:** active
- **Detected:** active
- **Drift:** none

This means the discovery system has confirmed that the running services, loaded models, and node state all match what the operator declared. Any mismatch (e.g., a service stopped, a different model loaded) would flag drift and trigger investigation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The homelab uses YAML files in `homelab-iac` to declare node intent, hardware, and services — enabling version-controlled, reproducible infrastructure. |
| **VRAM** | Video Random-Access Memory | The 11 GB VRAM on the GTX 1080 Ti is the hard constraint determining which models can run on this node. |
| **GGUF** | GPT-Generated Unified Format | The model file format used by llama.cpp; `qwen2.5-coder-7b` is stored as a GGUF file on NVMe. |
| **MoE** | Mixture of Experts | A model architecture (used on `agx-orin` with Qwen4-35B-A3B) where only a subset of parameters activates per token —

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:35 AM EST.*
