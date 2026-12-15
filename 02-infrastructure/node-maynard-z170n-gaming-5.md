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
| Service | llama-server |
| Port | 8080 |
| Unit | Templated via inventory |
| State | enabled |
| Model | qwen2.5-coder-7b |

The service is defined with `state: enabled` in the infrastructure profile and detected as `running` on port 8080 with the `qwen2.5-coder-7b` model loaded. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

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
| Defined | active |
| Detected | active |
| Drift | none |

Zero drift means the node's observed state perfectly matches operator-authored intent. No reconciliation is needed.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103`. SSH port and FQDN are resolved from `inventory.json` at runtime via template variables. The node is marked `registered: true`, meaning discovery and monitoring systems actively track it.

### systemd Service

The `llama-server` service runs as a systemd unit (the unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The init system for this node is declared in inventory. The service is set to `enabled`, ensuring it starts on boot.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—providing a hardware inventory layer separate from the service/role definitions in `profile_infra.yaml`.

### IaC Repository Layout

| Path | Purpose |
|------|---------|
| `~/homelab-iac/profile_infra.yaml` | Node roles, services, drift |
| `~/homelab-iac/inventory.json` | Runtime values (IP, RAM, OS) |
| `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml` | Hardware specs |

### Expansion Path

With two empty DIMM slots and a 64 GB max capacity, memory can be doubled to 32 GB without replacing existing modules. The GTX 1080 Ti provides 11 GB VRAM, sufficient for the current 7B-parameter model. Larger models would require quantization or offloading.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current mainstream RAM standard |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **VRAM** | Video RAM — memory on a GPU, critical for model inference |
| **systemd** | Linux init system and service manager; handles starting/stopping daemons |
| **drift** | Mismatch between declared intent and observed reality on a node |
| **bare-metal** | Running directly on hardware without a hypervisor or VM layer |
| **tier-1-fast-tactician** | Homelab role label: low-latency, quick-response inference node |
| **code-scout** | Planned role: automated code review or scouting workflows |
| **llama-server** | A lightweight HTTP server for running GGUF-format language models locally |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-focused language model from the Qwen family |
| **YAML** | Yet Another Markup Language — human-readable config format using indentation |
| **templated** | A value resolved at runtime from an external source (e.g., inventory.json) |

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:12 AM EST.*
