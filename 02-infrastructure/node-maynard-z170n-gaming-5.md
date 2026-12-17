# Compute Node: maynard-Z170N-Gaming-5

## Purpose & Architecture

`maynard-Z170N-Gaming-5` (`192.168.1.103`) is a bare-metal inference node serving as the homelab's **tier-1-fast-tactician**. It delivers low-latency language model responses optimized for code generation and completion tasks. A planned future role as **code-scout** suggests expansion into automated code review or scouting workflows.

The node runs a single primary service—`llama-server`—on port **8080**, currently serving the `qwen2.5-coder-7b` model. It is registered, active, and shows **zero drift** between defined intent and detected reality.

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

## Configuration & Components

### Infrastructure Definition

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM, OS, init system, and Docker status.

### Service Definition

| Property | Value |
|----------|-------|
| Service name | `llama-server` |
| Port | 8080 |
| Unit file | `${INVENTORY...services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with a templated port and unit reference in `profile_infra.yaml`, while discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded. The `future` services list is empty—no additional services are planned.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment. The `code-scout` role is aspirational and excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

Zero drift means the node's observed runtime state matches the operator-authored intent exactly. No reconciliation is needed.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103` on a templated SSH port and FQDN, both resolved from `inventory.json`. The `llama-server` API is exposed on port **8080**, making it available to other homelab services (e.g., `raphael-rag` on `agx-orin`) for inference requests.

### Service Management

The `llama-server` runs as a systemd unit (state: `enabled`), meaning it starts automatically on boot. The unit file name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the declaration DRY and inventory-driven.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, full DIMM slot inventory with manufacturer codes and part numbers—providing a hardware-level source of truth separate from the service-oriented `profile_infra.yaml`.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, stored in `~/homelab-iac/inventory.json`. All `${INVENTORY.*}` template references resolve against this snapshot at playbook execution time.

### Expansion Notes

- **RAM**: Two empty DIMM slots (ChannelA-DIMM1, ChannelB-DIMM1) allow up to 64 GB total. Adding matched pairs would improve model-serving headroom.
- **GPU**: The GTX 1080 Ti (11 GB VRAM) comfortably hosts the 7B-parameter `qwen2.5-coder-7b` model. Larger models would require quantization or a GPU upgrade.
- **BIOS**: Version F5 dates from April 2016. A BIOS update could improve memory compatibility and enable higher DDR4 speeds if newer modules are installed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **BIOS** | Basic Input/Output System — firmware that initializes hardware before the OS boots. |
| **DDR4** | Double Data Rate 4 SDRAM — the current-generation (pre-DDR5) memory standard. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick that slots into the motherboard. |
| **DRIFF** | Drift — the difference between *defined* (intended) state and *detected* (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to this host on the network. |
| **GPU** | Graphics Processing Unit — a specialized processor used here for accelerated model inference. |
| **IaC** | Infrastructure as Code — managing servers via declarative YAML/JSON rather than manual setup. |
| **LLM** | Large Language Model — an AI model (e.g., Qwen 2.5 Coder 7B) that generates text/code. |
| **MT/s** | Mega Transfers per second — memory speed metric; higher = faster data throughput. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to the node. |
| **Systemd** | The init system and service manager on most modern Linux distributions. |
| **Tier-1-fast-tactician** | Role label meaning this node handles quick, low-latency inference tasks. |
| **VRAM** | Video RAM — memory on the GPU; determines the largest model that fits. |
| **x86_64** | 64-bit instruction set architecture used by Intel/AMD desktop CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:04 AM EST.*
