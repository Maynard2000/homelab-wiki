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
| Port | `8080` |
| Unit | Templated via inventory |
| State (defined) | enabled |
| State (detected) | running |
| Model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Role Definitions

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no role drift exists. The `code-scout` role is listed under `future`, meaning it is excluded from drift calculations and represents planned but unimplemented work.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | **none** |

This node is fully converged. The operator's declared intent matches the machine-observed reality across all dimensions: registration, roles, services, and model loading.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, per-slot memory details including manufacturer codes and part numbers—providing a hardware-level inventory complement to the service-level `profile_infra.yaml` declaration.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`. The node is reachable on the `192.168.1.0/24` LAN at `192.168.1.103`.

### Systemd Service

The `llama-server` service runs as a systemd unit (the node's init system is templated via inventory). The unit name is resolved from `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`. The service is set to `enabled` state, ensuring it starts automatically on boot without manual intervention.

### IaC Repository

The node's full configuration lives in `~/homelab-iac`, with the inventory snapshot dated `2026-12-03T13:50:21Z`. The schema version is `1.0`. All templated values follow the `${INVENTORY.<node>.<key>}` pattern, keeping secrets and environment-specific values out of the YAML and into the inventory file.

### Comparison with Homelab Peers

Unlike `agx-orin` (which shows drift—defined active but detected unreachable), `maynard-Z170N-Gaming-5` is fully operational. It serves a smaller model (`qwen2.5-coder-7b` vs. `Qwen4-35B-A3B` on the AGX Orin), consistent with its tier-1-fast-tactician role prioritizing speed over depth.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative YAML/JSON rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `host.lan`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current mainstream RAM standard |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot |
| **x86_64** | 64-bit CPU architecture used by Intel and AMD desktop processors |
| **GPU** | Graphics Processing Unit — parallel processor used here for AI inference acceleration |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **Tier-1-fast-tactician** | Homelab role: fast, low-latency inference for quick tasks like code completion |
| **Bare-metal inference** | Running AI models directly on hardware without containerization overhead |
| **Code-scout** | Planned future role for automated code review/scouting (not yet implemented) |
| **Systemd** | Init system and service manager for Linux; handles starting/stopping services |
| **LLM** | Large Language Model — AI model capable of text generation and code completion |
| **GGUF** | File format for quantized LLM weights used by llama.cpp |
| **Schema version** | Version tag for the YAML structure format, ensuring parsers handle fields correctly |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:48 PM EST.*
