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
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with a templated unit name and port, resolved at deploy time from the inventory. Detection confirms the service is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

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
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

Zero drift means the node's observed state matches the operator-authored intent exactly. No remediation is required.

## Deployment & Wiring

### Network Endpoint

The node is reachable at `192.168.1.103` with SSH and FQDN resolved from inventory. The `llama-server` API is exposed on port **8080**, making it available to other homelab nodes for inference requests.

### Service Management

The `llama-server` runs as a systemd unit (state: enabled), meaning it starts automatically on boot. The unit name is templated from inventory, allowing consistent naming across the fleet. The service is detected as `running`, confirming it is both enabled and currently active.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, DIMM slot population, and memory speeds—providing the ground truth for hardware discovery and validation.

### Integration Points

- **Inventory source**: `~/homelab-iac/inventory.json` — single source of truth for endpoint and service templating.
- **Profile declaration**: `~/homelab-iac/profile_infra.yaml` — defines roles, services, and drift tracking.
- **Hardware record**: `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml` — physical hardware facts.
- **Inventory snapshot**: Last refreshed `2026-12-03T13:50:21Z`.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, memory can be doubled to 32 GB without replacing existing modules. The GTX 1080 Ti provides 11 GB of VRAM, sufficient for the current 7B-parameter model. The planned `code-scout` role may require additional model loading or orchestration changes but no hardware changes are indicated at this time.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node on the network. |
| **VRAM** | Video RAM — memory on a GPU used for model weights and inference buffers. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick that plugs into a motherboard slot. |
| **MT/s** | Mega Transfers per second — memory speed rating; 2133 MT/s is standard DDR4-2133. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the memory standard used on this platform. |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware before the OS boots. |
| **systemd** | The init system and service manager on most modern Linux distributions. |
| **drift** | The difference between defined intent and detected reality; zero drift means perfect alignment. |
| **tier-1-fast-tactician** | Role designation for a low-latency, quick-response inference node. |
| **bare-metal-inference** | Running AI models directly on hardware without containerization or virtualization. |
| **code-scout** | Planned future role for automated code review or scouting workflows. |
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled files. |
| **llama-server** | A lightweight HTTP server for running GGUF-format language models locally. |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-focused language model from the Qwen family. |
| **x86_64** | 64-bit processor architecture standard used by Intel and AMD desktop CPUs. |
| **GGUF** | A model file format optimized for efficient local inference with llama.cpp-based servers. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:38 AM EST.*
