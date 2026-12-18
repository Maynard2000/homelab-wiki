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
| Model loaded | `qwen2.5-coder-7b` |

The service is defined with a templated port and unit name, resolved at deploy time from the inventory. The detected state confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the state semantics in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the node's observed runtime state matches the operator-authored intent exactly. This is the ideal state for all homelab nodes.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103`. SSH port, FQDN, and other endpoint details are resolved from `inventory.json` via templated variables. The node is marked `registered: true`, meaning discovery and monitoring systems are actively tracking it.

### systemd Service

The `llama-server` service runs as a systemd unit (the node's init system is referenced via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name is templated in `profile_infra.yaml` and resolved from inventory at provisioning time. The service is set to `enabled`, ensuring it starts on boot.

### Hardware Detail File

A dedicated hardware YAML file exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—DMI vendor data, BIOS version, memory slot population, and module part numbers—providing a hardware-level inventory separate from the service-level `profile_infra.yaml` declaration.

### IaC Repository Layout

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Node roles, services, drift status |
| `hardware/maynard-z170n-gaming-5.yaml` | Hardware specs & memory map |
| `inventory.json` | Runtime values (IP, ports, RAM) |

All three files work together: `inventory.json` supplies concrete values, `profile_infra.yaml` defines intent and state tracking, and the hardware YAML captures physical-layer detail.

### GPU & Model Fit

The GTX 1080 Ti provides 11 GB VRAM, sufficient for the `qwen2.5-coder-7b` model. This is a smaller model compared to what runs on `agx-orin` (Qwen4-35B), making this node the fast-response tier optimized for quick code completions rather than deep reasoning tasks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files instead of manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.local`) |
| **DDR4** | Double Data Rate 4 — current-generation RAM standard; speed measured in MT/s |
| **MT/s** | Mega Transfers per second — memory bandwidth metric; higher = faster RAM |
| **VRAM** | Video RAM — memory on a GPU; determines how large a model can run on-device |
| **systemd** | The init system and service manager on most modern Linux distros; controls what runs at boot |
| **Drift** | Mismatch between declared intent (`defined`) and observed reality (`detected`); zero drift = perfect alignment |
| **Bare-metal** | Running directly on hardware without a hypervisor or VM layer |
| **Tier-1-fast-tactician** | Homelab role label for a node optimized for fast, low-latency inference |
| **Code-scout** | Planned future role for automated code review/scouting workflows |
| **DMI** | Desktop Management Interface — standardized data about hardware (vendor, board, BIOS) |
| **DIMM** | Dual Inline Memory Module — a physical RAM stick |
| **YAML** | Yet Another Markup Language — human-readable config format used throughout the IaC repo |
| **LLM** | Large Language Model — AI model capable of text generation, completion, and reasoning |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:50 AM EST.*
