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

The service is defined with `state: enabled`, meaning it should start automatically on boot. Detection confirms it is currently **running** on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The **future** role `code-scout` is excluded from drift calculations per the schema's state semantics.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches exactly what discovery has observed on the machine. This is the ideal state for all homelab nodes.

### Hardware Detail File

A dedicated hardware YAML file exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—DMI/SMBIOS data including vendor strings, BIOS version, full memory slot inventory with manufacturer codes and part numbers. It serves as the authoritative hardware reference separate from the role/service definitions in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`. The node is reachable on the local network at `192.168.1.103`.

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (the unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The service is set to `enabled`, ensuring it starts on boot without manual intervention.

The model served is `qwen2.5-coder-7b`, a 7-billion parameter code-focused language model. This fits comfortably within the GTX 1080 Ti's 11 GB VRAM, making this node well-suited for fast, low-latency code completion tasks.

### Registration & Discovery

The node is marked `registered: true` in `profile_infra.yaml`, meaning it is actively tracked by the homelab's discovery and drift-detection pipeline. The inventory snapshot timestamp (`2026-12-03T13:50:21Z`) reflects the last time the full infrastructure state was captured.

### Comparison with Homelab Peers

Unlike `agx-orin` (which shows drift—defined as active but detected as unreachable), `maynard-Z170N-Gaming-5` is fully operational with no discrepancies. The node's x86_64 architecture and dedicated GPU make it distinct from the ARM-based Jetson nodes in the fleet.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot before the OS loads. |
| **DDR4** | Double Data Rate 4 — a generation of RAM offering higher bandwidth than DDR3. |
| **DIMM** | Dual In-line Memory Module — the physical stick of RAM inserted into a motherboard slot. |
| **DMI** | Desktop Management Interface — a standard for reporting hardware info (vendor, board, BIOS) to software. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node on the network. |
| **GPU** | Graphics Processing Unit — a processor optimized for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code — managing servers via declarative config files instead of manual setup. |
| **LLM** | Large Language Model — an AI model trained on text to generate and complete language. |
| **MT/s** | Mega Transfers per second — a measure of memory bandwidth (not the same as MHz). |
| **SMBIOS** | System Management BIOS — the data standard behind DMI hardware reporting. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions. |
| **VRAM** | Video RAM — memory on a GPU, critical for fitting large AI models. |
| **x86_64** | The 64-bit instruction set architecture used by Intel and AMD desktop CPUs. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for speed and low-latency responses. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:02 AM EST.*
