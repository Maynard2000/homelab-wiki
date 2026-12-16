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
| Unit | `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with a templated unit name and port, resolved at deploy time from the inventory. The detected state confirms the service is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |

Zero drift indicates the node's observed state matches operator-authored intent exactly. No remediation is required.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103` via SSH on a port defined in inventory (`${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`). Its FQDN is also inventory-resolved. The `llama-server` API listens on port **8080**, making it accessible to other homelab nodes for inference requests.

### Systemd Service

The service unit name is templated via inventory. Based on the homelab convention (consistent with other nodes like `agx-orin` which uses `llama-server.service`), the unit is expected to be `llama-server.service`. It is set to **enabled**, meaning it starts automatically on boot via systemd.

### Hardware Detail File

A dedicated hardware profile exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—discovered via hardware probing. It serves as the ground truth for physical inventory and feeds into the templated `memory_gb` and other hardware fields in `profile_infra.yaml`.

### IaC Integration

The node participates in the homelab's Infrastructure-as-Code pipeline:

1. **Inventory** (`inventory.json`) stores node-specific values (IP, SSH port, RAM, OS, service ports/units).
2. **Hardware YAML** (`hardware/maynard-z170n-gaming-5.yaml`) stores discovered hardware facts.
3. **Profile** (`profile_infra.yaml`) declares roles, services, and drift status using templated references.
4. **Discovery** refreshes the `detected` fields, comparing them against `defined` to compute drift.

This separation ensures hardware facts, operator intent, and observed reality are tracked independently, enabling automated drift detection.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node has room for up to 48 GB additional RAM. The G.Skill modules are rated for 3200 MT/s but currently clock at 2133 MT/s—a platform limitation of the Z170 chipset with the i7-6700K. Any memory upgrade should account for this speed ceiling.

The future `code-scout` role will likely require additional model storage or a second model loaded on the GTX 1080 Ti's 11 GB VRAM, depending on model size and quantization.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node on the network |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick plugged into the motherboard |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the RAM standard used on this board |
| **MT/s** | Mega Transfers per second — measures memory data rate |
| **VRAM** | Video RAM — memory on the GPU, used for model weights during inference |
| **Drift** | Mismatch between defined (intended) state and detected (actual) state of a node |
| **Systemd** | The init system and service manager on Linux; controls which services start at boot |
| **Bare-metal** | Running directly on physical hardware, not inside a VM or container |
| **Tier-1-fast-tactician** | Homelab role label for a low-latency, quick-response inference node |
| **Code-scout** | Planned future role for automated code review or scouting workflows |
| **LLM** | Large Language Model — the AI model family served by `llama-server` |
| **GGUF** | A model file format used by llama.cpp for efficient local inference |
| **RAG** | Retrieval-Augmented Generation — combining search with LLM generation |
| **SSH** | Secure Shell — encrypted remote terminal access to a machine |

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:12 AM EST.*
