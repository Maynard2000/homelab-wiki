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

The service is defined with `state: enabled`, meaning it starts automatically on boot. Detection confirms it is currently **running** on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

Roles follow a three-tier declaration model:

| Tier | Roles |
|------|-------|
| Defined (intent) | tier-1-fast-tactician, bare-metal-inference |
| Detected (reality) | tier-1-fast-tactician, bare-metal-inference |
| Future (planned) | code-scout |

Defined and detected roles match exactly—no drift. The `code-scout` role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the node's observed state perfectly matches operator intent. This is the ideal state for all homelab nodes.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a hardware ground truth separate from the role/service declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `inventory.json` |
| SSH port | `inventory.json` |
| FQDN | `inventory.json` |
| LLM port | 8080 (detected) |

All endpoint values are templated from `~/homelab-iac/inventory.json`, keeping secrets and environment-specific values out of the profile YAML. The node is reachable at `192.168.1.103`.

### Systemd Service

The `llama-server` service runs as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The unit is set to `enabled`, ensuring it starts at boot without manual intervention. The init system for this node is declared in inventory and resolved at deployment time.

### Model Serving

The node serves `qwen2.5-coder-7b` via `llama-server` on port 8080. This is a GGUF-format model optimized for code tasks. The 11 GB VRAM on the GTX 1080 Ti comfortably fits the 7B parameter model at typical quantization levels.

### Registration & Discovery

The node is marked `registered: true` in `profile_infra.yaml`, meaning it participates in automated discovery and drift detection. The discovery process compares detected roles, services, and status against defined intent, flagging any divergence.

### IaC Repository Structure

```
~/homelab-iac/
├── inventory.json          # Environment-specific values
├── profile_infra.yaml      # Node declarations & roles
└── hardware/
    └── maynard-z170n-gaming-5.yaml  # Hardware ground truth
```

The separation of concerns keeps hardware facts, service intent, and environment values in distinct files, enabling clean templating and reducing duplication.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code—managing servers via declarative YAML/JSON rather than manual setup |
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix |
| **DIMM** | Dual In-line Memory Module—a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—current mainstream RAM standard |
| **MT/s** | Mega Transfers per second—memory speed rating |
| **VRAM** | Video RAM—memory on a GPU, critical for model inference |
| **GGUF** | A binary format for storing quantized language models, used by llama.cpp |
| **Drift** | Divergence between declared intent (defined) and observed reality (detected) |
| **Tier-1-fast-tactician** | Role label for a node optimized for fast, low-latency inference |
| **Bare-metal inference** | Running AI models directly on hardware without containerization overhead |
| **Code-scout** | Planned future role for automated code review/scouting workflows |
| **Systemd** | The init system and service manager on most modern Linux distributions |
| **Unit** | A systemd service definition file controlling how a program starts/stops |
| **Schema version** | A version tag on YAML files ensuring parsers handle structure correctly |
| **State semantics** | Rules defining how `defined`, `detected`, and `future` states interact for drift calculation |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:51 PM EST.*
