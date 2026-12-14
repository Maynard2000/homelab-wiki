# Compute Node: maynard-Z170N-Gaming-5

## Purpose & Architecture

`maynard-Z170N-Gaming-5` (`192.168.1.103`) is a bare-metal inference node serving as the homelab's **tier-1-fast-tactician**. It delivers low-latency language model responses optimized for code generation and completion tasks. A planned future role as **code-scout** suggests expansion into automated code review or scouting workflows.

### Hardware Platform

| Component | Specification |
|-----------|--------------|
| Motherboard | Gigabyte Z170N-Gaming 5 |
| CPU | Intel Core i7-6700K @ 4.00 GHz |
| Architecture | x86_64 |
| GPU | NVIDIA GeForce GTX 1080 Ti |
| BIOS | F5 (04/25/2016) |

### Memory Configuration

The board has 4 DIMM slots with a maximum capacity of 64 GB. Currently populated with 16 GB across two channels:

| Slot | Size | Type | Speed |
|------|------|------|-------|
| ChannelA-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelA-DIMM1 | Empty | — | — |
| ChannelB-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelB-DIMM1 | Empty | — | — |

Modules are G.Skill F4-3200C16-8GTZ (rated for 3200 MT/s but running at 2133 MT/s due to platform limitations). Two slots remain available for future expansion.

### Roles

- **Defined & Detected**: `tier-1-fast-tactician`, `bare-metal-inference`
- **Future**: `code-scout`

The node is registered, active, and shows **zero drift** between defined intent and detected reality.

## Configuration & Components

### Infrastructure Definition

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM, OS, init system, and Docker status.

### Service Definition

| Property | Value |
|----------|-------|
| Service Name | `llama-server` |
| Port | 8080 |
| Unit | Templated (`services.llm.unit`) |
| State | enabled |
| Loaded Model | `qwen2.5-coder-7b` |

The detected state confirms `llama-server` is actively running on port 8080 serving the `qwen2.5-coder-7b` model. This matches the defined intent exactly.

### Hardware Detail File

`homelab-iac/hardware/maynard-z170n-gaming-5.yaml` stores low-level hardware discovery data including vendor strings, BIOS version, and per-slot memory details. This file supports automated drift detection and hardware inventory reconciliation.

## Deployment/Wiring

### Network & Ports

| Port | Purpose |
|------|---------|
| 22 | SSH (remote management) |
| 8080 | llama-server inference API |

The SSH port is templated via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`. The inference endpoint is confirmed on port 8080.

### systemd Service

The `llama-server` runs as a systemd unit (defined via template `services.llm.unit`). It is set to `enabled` state, ensuring it starts on boot. The service serves the `qwen2.5-coder-7b` GGUF model on port 8080.

### Drift Status

```
defined:  active
detected: active
future:   active
drift:    none
```

No configuration drift exists. The node's observed state perfectly matches its declared intent in `profile_infra.yaml`.

### Inventory Integration

The node is `registered: true` in the infrastructure profile, meaning it participates in automated discovery, drift detection, and deployment pipelines. The inventory snapshot date is `2026-12-03T13:50:21Z`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **CPU** | Central Processing Unit — the primary processor executing instructions. |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math, ideal for ML inference. |
| **DDR4** | Double Data Rate 4 — a generation of RAM offering higher bandwidth than DDR3. |
| **MT/s** | Mega Transfers per second — measures memory data rate. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick. |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access. |
| **systemd** | The default init system and service manager on most Linux distributions. |
| **drift** | Discrepancy between declared configuration (intent) and observed reality. |
| **bare-metal** | Running directly on hardware without a hypervisor or VM layer. |
| **tier-1-fast-tactician** | Role designation: a fast-response inference node for quick tasks. |
| **code-scout** | Future role: automated code review/scanning capability. |
| **GGUF** | A model file format optimized for llama.cpp-based inference servers. |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-specialized language model from the Qwen family. |
| **IaC** | Infrastructure as Code — managing systems through declarative config files. |
| **FQDN** | Fully Qualified Domain Name — a complete domain address (e.g., `host.lan`). |

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:44 PM EST.*
