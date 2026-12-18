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
| State | enabled |
| Model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is currently **running** and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the state semantics in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the operator's declared intent matches machine-observed reality exactly. This is the target state for all homelab nodes.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103` via SSH (port templated from inventory). Its FQDN is also resolved from `inventory.json`. The node is **registered** (`registered: true`), meaning discovery and monitoring systems actively track it.

### systemd Service

The `llama-server` service runs as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is templated through `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the profile portable across environments. The service is set to `enabled`, ensuring it starts automatically on boot without manual intervention.

### Inventory-Driven Templating

All node-specific values flow from a single source of truth:

```
~/homelab-iac/inventory.json
        ↓
profile_infra.yaml (templated references)
        ↓
Node runtime configuration
```

This means changing an IP, port, or unit name requires updating only `inventory.json`—the profile propagates the change everywhere. The inventory snapshot date is `2026-12-03T13:50:21Z`.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, DIMM slot population, module part numbers—providing a hardware-level audit trail separate from the service-level profile.

### GPU & Inference Path

The NVIDIA GeForce GTX 1080 Ti provides GPU acceleration for inference workloads. With 16 GB of system RAM and the 1080 Ti's VRAM, the node is sized to serve 7B-parameter models like `qwen2.5-coder-7b` with comfortable headroom. The tier-1-fast-tactician role reflects this design: prioritize speed and responsiveness over model size.

### Expansion Path

Two empty DIMM slots allow RAM expansion up to 64 GB. The `code-scout` future role may benefit from additional memory if scouting workflows require larger context windows or multiple concurrent model loads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a specific host (e.g., `maynard.local`) |
| **GPU** | Graphics Processing Unit—a processor optimized for parallel math, used here for AI inference acceleration |
| **IaC** | Infrastructure as Code—managing servers via declarative config files instead of manual setup |
| **LLM** | Large Language Model—an AI model trained on text to generate and complete language |
| **RAM** | Random Access Memory—volatile working memory; 16 GB currently installed |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access to a machine |
| **systemd** | The init system and service manager on most modern Linux distributions; handles starting/stopping services |
| **VRAM** | Video RAM—memory on the GPU, separate from system RAM |
| **YAML** | Yet Another Markup Language—a human-readable config file format using indentation |
| **Drift** | The gap between declared intent (defined) and observed reality (detected); zero drift = perfect alignment |
| **Tier-1-fast-tactician** | Homelab role designation: a fast-response inference node prioritizing low latency |
| **Bare-metal inference** | Running AI models directly on hardware without containerization or virtualization overhead |
| **Code-scout** | Planned future role for automated code review and scouting workflows |
| **DIMM** | Dual In-line Memory Module—a physical RAM stick inserted into a motherboard slot |
| **MT/s** | Mega Transfers per second—memory speed rating; higher = faster data throughput |
| **Inventory snapshot** | A timestamped capture of all node facts from `inventory.json`, used as the authoritative reference point |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:04 PM EST.*
