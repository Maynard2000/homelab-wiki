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

The service is defined with `state: enabled`, meaning it starts on boot. Detection confirms it is currently **running** on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no role drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches exactly what discovery has observed on the machine. This is the ideal state for all homelab nodes.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—DMI/SMBIOS data including vendor strings, BIOS version, memory slot population, and part numbers. It serves as the ground truth for hardware discovery and feeds into the templated inventory references.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Service

The `llama-server` service is managed as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). With `state: enabled`, the unit is configured to start automatically at boot. The node's init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}` in the profile.

### Model Serving

The node serves `qwen2.5-coder-7b` on port 8080 via `llama-server`. This is a 7-billion parameter model from the Qwen 2.5 Coder family, specialized for code tasks. The GTX 1080 Ti (11 GB VRAM) provides sufficient GPU memory for this model at typical quantization levels.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, captured from the `~/homelab-iac` repository. The node is marked `registered: true`, confirming it is an active, managed member of the homelab fleet.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, memory can be doubled or quadrupled without replacing existing modules. This would support larger models or additional concurrent workloads as the node's role evolves toward `code-scout`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `maynard.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math, used here for AI inference acceleration. |
| **VRAM** | Video RAM — memory on a GPU card; the GTX 1080 Ti has 11 GB. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick that plugs into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the standard RAM type for this platform. |
| **MT/s** | Mega Transfers per second — measures memory bandwidth; higher is faster. |
| **BIOS** | Basic Input/Output System — low-level firmware that initializes hardware before the OS boots. |
| **DMI/SMBIOS** | Desktop Management Interface / System Management BIOS — standards for reporting hardware details to software. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages how services start, stop, and restart. |
| **unit** | In systemd, a unit is a configuration file defining a service, mount, timer, or other managed resource. |
| **drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift = perfect alignment. |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup. |
| **YAML** | YAML Ain't Markup Language — a human-readable data format used throughout the homelab for configuration. |
| **templated** | A value referencing another source (like `${INVENTORY.*}`) resolved at runtime rather than hardcoded. |
| **ll

---
*Curated by Raphael from Git + RAG on 2026-12-15 06:23 AM EST.*
