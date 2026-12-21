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

The service is the sole workload on this node. The unit name is templated from inventory, allowing consistent deployment across environments without hardcoding.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly, confirming **zero drift**. The `future` role of `code-scout` is excluded from drift calculations per the state semantics defined in `profile_infra.yaml`.

### Drift Status

The node's status block reports:

- **Defined:** active
- **Detected:** active
- **Future:** active
- **Drift:** none

This means the machine's observed state aligns exactly with operator-authored intent. No reconciliation is needed.

## Deployment & Wiring

### Network & Access

| Endpoint | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API Port | 8080 |

All endpoint values are resolved at runtime from `inventory.json`, keeping the IaC repo portable across network changes.

### Systemd Service

The `llama-server` service is managed as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit is set to `enabled`, meaning it starts automatically on boot. The service binds to port 8080 and serves the `qwen2.5-coder-7b` model via an OpenAI-compatible API endpoint.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, DIMM slot population, and part numbers—providing a hardware inventory record separate from the service-level profile in `profile_infra.yaml`.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values resolve against this snapshot. Any changes to the node's IP, RAM, or service configuration require updating `inventory.json` and re-running discovery to refresh detected state.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, this node has headroom for memory upgrades. The GTX 1080 Ti (11 GB VRAM) comfortably hosts the current 7B-parameter model. The planned `code-scout` role may require additional model loading or orchestration changes, but no future services are currently defined (`future: []` in the services block).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current standard RAM type |
| **MT/s** | Mega Transfers per second — memory speed rating |
| **VRAM** | Video RAM — memory on a GPU, critical for model inference |
| **LLM** | Large Language Model — AI model that generates text/code |
| **Drift** | Mismatch between defined intent and detected reality on a node |
| **Systemd** | Linux init system and service manager |
| **Bare-metal** | Running directly on hardware without a hypervisor or VM |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node |
| **Code-scout** | Planned future role for automated code review/scouting |
| **Schema version** | Version tag on the IaC profile ensuring backward-compatible parsing |
| **Inventory snapshot** | Timestamped capture of all node facts used to resolve template variables |

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:12 AM EST.*
