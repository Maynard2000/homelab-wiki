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
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no drift. The `code-scout` role is planned but excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active

This clean state means the operator's intent in `profile_infra.yaml` aligns exactly with what discovery finds on the machine.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM port | 8080 (detected) |

All endpoint values are resolved at runtime from `~/homelab-iac/inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Unit

The `llama-server` service runs as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The node's init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}`. The unit is set to `enabled`, ensuring it starts automatically on boot without manual intervention.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a hardware inventory layer separate from the service/role declarations in `profile_infra.yaml`.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, using schema version **1.0**. The IaC repository lives at `~/homelab-iac`.

### Comparison with Homelab Peers

| Node | Role | GPU | Drift |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | present |

Maynard handles fast, tactical code inference while the AGX Orin handles deeper strategic workloads. Maynard is currently the only node with zero drift.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.homelab.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick plugged into the motherboard |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the RAM standard used on this board |
| **MT/s** | Mega Transfers per second — memory speed metric; 2133 MT/s means 2133 million data transfers/sec |
| **BIOS** | Basic Input/Output System — low-level firmware that initializes hardware before the OS boots |
| **Drift** | The gap between what's declared in config (intent) and what's actually running (reality) |
| **Systemd** | The init system and service manager on most modern Linux distros; manages daemons and boot-time services |
| **Unit** | A systemd unit file defines how a service starts, stops, and restarts |
| **Schema version** | A version tag on the config format; ensures tooling parses files correctly |
| **Tier-1-fast-tactician** | Homelab role: handles quick, latency-sensitive inference tasks (code completion, short prompts) |
| **Bare-metal inference** | Running AI models directly on hardware without containerization or virtualization |
| **Code-scout** | Planned future role: automated code review or code-quality scouting workflows |
| **GTX 1080 Ti** | NVIDIA's Pascal-architecture GPU (2017); 11 GB VRAM; capable of running 7B-parameter models |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-focused language model from Alibaba's Qwen family |
| **llama-server** | The inference server binary (from llama.cpp ecosystem) that serves GGUF models via an API |

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:36 PM EST.*
