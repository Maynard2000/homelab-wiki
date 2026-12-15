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
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |

Zero drift means the node's observed state matches operator intent exactly. No remediation is required.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a ground-truth reference for hardware audits and upgrade planning.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM API Port | 8080 |

All endpoint values are resolved at runtime from `inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Integration

The `llama-server` service runs as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the same profile to work across different unit naming conventions without modification.

### Inventory Source

The node's configuration originates from:

- **Profile**: `homelab-iac/profile_infra.yaml` — role definitions, service declarations, drift tracking
- **Hardware**: `homelab-iac/hardware/maynard-z170n-gaming-5.yaml` — board specs, memory topology
- **Inventory**: `~/homelab-iac/inventory.json` — runtime-resolved values (IP, RAM, OS, ports)

The inventory snapshot timestamp is `2026-12-03T13:50:21Z`, indicating the last full discovery pass.

### Comparison with Cluster Peers

Unlike `agx-orin` (which runs `Qwen4-35B-A3B` and shows drift with an unreachable detected state), `maynard-Z170N-Gaming-5` is fully operational with no gaps between intent and reality. It serves a smaller but specialized model (`qwen2.5-coder-7b`) suited to its GTX 1080 Ti's 11 GB VRAM and the tier-1-fast-tactician role's latency requirements.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.homelab.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current mainstream RAM standard |
| **MT/s** | Mega Transfers per second — memory speed metric (often loosely called MHz) |
| **VRAM** | Video RAM — memory on a GPU, critical for model loading |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot |
| **systemd** | The default init system and service manager on most Linux distributions |
| **drift** | The difference between defined (intended) state and detected (actual) state |
| **tier-1-fast-tactician** | Role label for a low-latency, quick-response inference node |
| **bare-metal-inference** | Running AI models directly on hardware without containerization |
| **code-scout** | Planned future role for automated code review/scouting tasks |
| **IaC** | Infrastructure as Code — managing systems via declarative config files |
| **YAML** | Yet Another Markup Language — human-readable config format |
| **llama-server** | A lightweight HTTP server for running GGUF-format language models locally |
| **GGUF** | A model file format optimized for CPU/GPU inference with llama.cpp |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-specialized language model from Alibaba's Qwen series |

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:23 AM EST.*
