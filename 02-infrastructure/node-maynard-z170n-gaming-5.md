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

The service is defined with `state: enabled` in the IaC profile, meaning it should start automatically on boot. Detection confirms it is currently **running** on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The **future** role `code-scout` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active

This means the operator's declared intent matches the machine-observed reality exactly. The loaded model on `:8080` is `qwen2.5-coder-7b`, matching the detected service state.

## Deployment & Wiring

### Network Endpoints

| Endpoint | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM API Port | 8080 |

All endpoint values are resolved at runtime from `~/homelab-iac/inventory.json` via the `${INVENTORY.maynard-Z170N-Gaming-5.*}` template syntax. This keeps sensitive or environment-specific values out of the committed YAML.

### Systemd Service

The `llama-server` service runs as a systemd unit (the `init` field is templated from inventory, confirming systemd as the init system). The unit name is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`. The service is set to `enabled`, ensuring it starts on boot without manual intervention.

### Hardware Detail File

A dedicated hardware profile exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level hardware facts—board vendor, BIOS version, DIMM slot population, memory speeds—discovered from the machine itself. It serves as the ground truth for hardware inventory and feeds into the higher-level `profile_infra.yaml` declarations.

### IaC Repository Structure

```
~/homelab-iac/
├── inventory.json          # Runtime values (IP, ports, RAM)
├── profile_infra.yaml      # Node roles, services, drift status
└── hardware/
    └── maynard-z170n-gaming-5.yaml  # Hardware discovery data
```

The separation of concerns is clean: `inventory.json` holds mutable environment facts, `profile_infra.yaml` declares intent and tracks drift, and `hardware/` stores discovered hardware specs. The inventory snapshot date is `2026-12-03T13:50:21Z`.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, this node has headroom for memory upgrades. The GTX 1080 Ti (11 GB VRAM) comfortably fits the 7B-parameter `qwen2.5-coder-7b` model. The future `code-scout` role may require additional services or model swaps, but no future services are currently defined (`future: []` in the services block).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.home.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick that plugs into the motherboard |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the current standard RAM type for this platform |
| **MT/s** | Mega Transfers per second — measures memory data rate (not clock speed) |
| **VRAM** | Video RAM — memory on the GPU, used for model weights and inference buffers |
| **Drift** | The gap between declared intent (defined) and observed reality (detected); zero drift means perfect alignment |
| **Tier-1-fast-tactician** | Role label for a node optimized for quick, low-latency inference responses |
| **Bare-metal inference** | Running AI models directly on hardware without containerization or virtualization |
| **Code-scout** | Planned future role for automated code review or scouting workflows |
| **Systemd** | The init system and service manager for modern Linux; handles starting/stopping services |
| **Unit** | A systemd unit file defines how a service starts, stops, and restarts |
| **LLM** | Large Language Model — AI models trained on text data for generation and completion tasks |
| **7B** | 7 billion parameters — the size of the `qwen2.5-coder-7b` model |
| **Schema version** | A versioning tag on config files to track structural changes over time |

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:25 PM EST.*
