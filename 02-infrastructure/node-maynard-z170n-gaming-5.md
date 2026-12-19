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
| Model loaded | `qwen2.5-coder-7b` |

The service is defined with a templated port and unit name in `profile_infra.yaml`, while discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded. The `loaded_models` field records the binding as `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is listed under `future` and is excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the machine's observed state matches the operator-authored intent exactly. No reconciliation is required.

## Deployment & Wiring

### Network & Endpoint

| Attribute | Value |
|-----------|-------|
| Hostname | `maynard-Z170N-Gaming-5` |
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. SSH access and FQDN are managed through the inventory file, keeping sensitive or environment-specific values out of the declarative YAML.

### Systemd Service

The `llama-server` service is managed as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit is set to **enabled**, ensuring it starts on boot. The unit name itself is templated in `profile_infra.yaml` via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing flexibility if the unit name changes across environments.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—discovered from the machine itself. It serves as the ground-truth hardware reference separate from the role/service declarations in `profile_infra.yaml`.

### IaC Repository Layout

```
~/homelab-iac/
├── inventory.json              # Environment-specific values
├── profile_infra.yaml          # Node roles, services, drift status
└── hardware/
    └── maynard-z170n-gaming-5.yaml  # Discovered hardware specs
```

The inventory snapshot date is **2026-12-03T13:50:21Z**, indicating the last time discovery refreshed the detected state.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node has headroom to double or quadruple its current 16 GB RAM. This would enable serving larger models or running additional inference workloads without hardware replacement. The GTX 1080 Ti (11 GB VRAM) is the current GPU constraint for model size selection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current mainstream RAM standard |
| **MT/s** | Mega Transfers per second — memory speed rating |
| **VRAM** | Video RAM — memory on a GPU, critical for model loading |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **drift** | Divergence between declared intent (defined) and observed reality (detected) |
| **tier-1-fast-tactician** | Role label for a node optimized for fast, low-latency inference |
| **bare-metal-inference** | Running AI models directly on hardware without containerization |
| **code-scout** | Planned future role for automated code review/scouting tasks |
| **llama-server** | A lightweight HTTP server for running GGUF-format language models |
| **GGUF** | A model file format optimized for CPU/GPU inference with llama.cpp |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-focused language model from the Qwen family |
| **templated** | A value referencing an external source (e.g., `${INVENTORY.*}`) resolved at runtime |
| **inventory.json** | The file storing environment-specific values (IPs, ports, paths) for templ

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:45 AM EST.*
