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
| Unit | Templated via inventory |
| State (defined) | enabled |
| State (detected) | running |
| Model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no drift. The `code-scout` role is planned but excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |
| Loaded models | `:8080` → `qwen2.5-coder-7b` |

Zero drift means the node's observed state matches the operator-authored intent exactly. This is the ideal state for all homelab nodes.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103` over SSH (port templated via inventory). Its FQDN is also resolved from the inventory file. The node is marked `registered: true`, meaning discovery and monitoring systems are actively tracking it.

### Systemd Service

The `llama-server` service runs as a systemd unit (the exact unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The service is set to `enabled`, ensuring it starts automatically on boot. It binds to port **8080** and serves the `qwen2.5-coder-7b` GGUF model.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, DIMM slot population, and part numbers—providing a hardware-level inventory complement to the role/service definitions in `profile_infra.yaml`.

### Inventory Templating

All node-specific values (IP, SSH port, RAM, OS, init system, Docker flag, service port/unit) are templated rather than hardcoded. This keeps `profile_infra.yaml` portable and avoids duplicating values that live in `inventory.json`. Updating a single inventory entry propagates across all references.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node has room for up to 48 GB additional RAM. The GTX 1080 Ti (11 GB VRAM) is the current GPU constraint for model size. The planned `code-scout` role may require additional services or model variants, which would be added under the `future` services block.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **BIOS** | Basic Input/Output System — firmware that initializes hardware before the OS boots. |
| **DDR4** | Double Data Rate 4 — current-generation SDRAM standard; this node runs DDR4 at 2133 MT/s. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick that slots into the motherboard. |
| **Drift** | The difference between *defined* (intended) state and *detected* (observed) state. Zero drift = perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to this node's IP. |
| **GGUF** | A binary model file format used by llama.cpp for quantized language models. |
| **GPU** | Graphics Processing Unit — here, a GTX 1080 Ti used for GPU-accelerated inference. |
| **IaC** | Infrastructure as Code — managing servers via declarative YAML/JSON rather than manual setup. |
| **IP** | Internet Protocol address — `192.168.1.103` on the local network. |
| **MT/s** | Mega Transfers per second — memory speed metric; higher = faster data throughput. |
| **SSH** | Secure Shell — encrypted remote terminal access; port is templated in inventory. |
| **Systemd** | The init system and service manager for most modern Linux distributions. |
| **Tier-1-fast-tactician** | Role label: a fast, low-latency inference node for quick code tasks. |
| **VRAM** | Video RAM — memory on the GPU; the 1080 Ti has 11 GB, limiting model size. |
| **x86_64** | 64-bit Intel/AMD architecture — the CPU instruction set family this node uses. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:25 PM EST.*
