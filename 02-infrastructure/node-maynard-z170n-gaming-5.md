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

Defined and detected roles match perfectly—no drift. The `code-scout` role is planned but excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the operator's intent (defined in `profile_infra.yaml`) matches the machine-observed reality exactly. The discovery process confirms both roles and service state align with declared configuration.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, and DIMM part numbers—providing a hardware-level inventory separate from the service/role declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| Address | 192.168.1.103 |
| SSH port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM port | 8080 |

The node is reachable on the local network at `192.168.1.103`. SSH access and FQDN are managed through `inventory.json` templating, keeping sensitive or environment-specific values out of the profile YAML.

### Systemd Service

The `llama-server` service runs as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). It is configured as `enabled`, ensuring automatic startup on boot. The service binds to port 8080 and serves the `qwen2.5-coder-7b` GGUF model.

### IaC Repository Structure

The node's configuration lives across two files in `~/homelab-iac`:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Roles, services, drift status |
| `hardware/maynard-z170n-gaming-5.yaml` | Hardware specs, memory, BIOS |
| `inventory.json` | Templated values (IP, ports, OS) |

The `profile_infra.yaml` uses a `schema_version: '1.0'` with an `inventory_snapshot` timestamp of `2026-12-03T13:50:21Z`, indicating when the last discovery refresh occurred.

### Comparison with Homelab Peers

This node is one of several compute nodes in the homelab. Unlike `agx-orin` (which runs Qwen4-35B and currently shows drift with an unreachable status), `maynard-Z170N-Gaming-5` is fully operational with no drift. The GTX 1080 Ti's 11 GB VRAM constrains it to smaller models like the 7B parameter `qwen2.5-coder-7b`, making it suited for fast, lightweight inference rather than deep strategic reasoning (which is handled by larger nodes).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative YAML/JSON rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.local`) |
| **GGUF** | A model file format used by llama.cpp for quantized language models |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current standard RAM type |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **VRAM** | Video RAM — memory on a GPU, critical for model size limits |
| **Drift** | Mismatch between defined intent and detected reality on a node |
| **Tier-1-fast-tactician** | Role label for a node optimized for quick, low-latency inference |
| **Bare-metal inference** | Running AI models directly on hardware without containerization |
| **Code-scout** | Planned role for automated code review/scouting workflows |
| **Systemd** | The init system and service manager on most modern Linux distributions |
| **Schema version** | A version tag ensuring YAML files conform to expected structure |
| **Inventory snapshot** | Timestamp of the last automated discovery/hardware scan |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:05 PM EST.*
