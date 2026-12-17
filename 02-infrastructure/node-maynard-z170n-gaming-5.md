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
| Model | `qwen2.5-coder-7b` |

The service is defined with a templated unit name and port, resolved at deploy time from the inventory. The detected state confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |
| Loaded models | `:8080` → `qwen2.5-coder-7b` |

Zero drift means the node's observed reality matches the operator-authored intent exactly. This is the target state for all homelab nodes.

### Hardware Detail File

A dedicated hardware file exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This captures low-level system facts—board vendor, BIOS version, per-slot memory details—separate from the role/service definitions in `profile_infra.yaml`. The separation keeps hardware discovery data distinct from operational intent.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved from `inventory.json` at provisioning time. The node is reachable and registered (`registered: true`).

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (init system referenced via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit is set to `enabled`, meaning it starts on boot. The detected state confirms it is currently `running`.

### IaC Repository Structure

```
~/homelab-iac/
├── inventory.json              # Source of truth for templated values
├── profile_infra.yaml          # Node roles, services, drift status
└── hardware/
    └── maynard-z170n-gaming-5.yaml  # Low-level hardware discovery
```

The inventory snapshot date is **2026-12-03T13:50:21Z**, indicating the last full discovery pass.

### Comparison with Peer Node

Unlike `agx-orin` (which shows drift—defined as active but detected unreachable), `maynard-Z170N-Gaming-5` is fully operational with no gaps between intent and reality. The `agx-orin` node runs a larger model (`Qwen4-35B-A3B`) on aarch64 architecture, while this node focuses on fast, code-specialized inference on x86_64 with dedicated GPU acceleration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current standard RAM type |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **BIOS** | Basic Input/Output System — firmware that boots the hardware |
| **GPU** | Graphics Processing Unit — parallel processor used here for AI inference |
| **systemd** | Linux init system responsible for starting and managing services |
| **drift** | Mismatch between defined intent and detected reality on a node |
| **bare-metal** | Running directly on hardware without a hypervisor or VM |
| **LLM** | Large Language Model — AI model for text/code generation |
| **GGUF** | File format for quantized LLM weights used by llama.cpp |
| **RAG** | Retrieval-Augmented Generation — technique combining search with LLM responses |
| **tier-1-fast-tactician** | Homelab role designation: low-latency, quick-response inference node |
| **code-scout** | Planned future role: automated code review/scouting agent |
| **inventory.json** | Central file storing per-node facts (IP, RAM, OS) referenced by templates |
| **profile_infra.yaml** | Declarative file defining node roles, services, and drift status |

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:12 AM EST.*
