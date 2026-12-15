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

### Role Assignment

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Drift | **none** |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the node's observed state matches operator intent exactly. This is the target state for all homelab nodes.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, DIMM slot population, and part numbers—providing a ground-truth reference for hardware audits and upgrade planning.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`, keeping `profile_infra.yaml` portable across environments.

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The unit is set to `enabled`, ensuring it starts automatically on boot without manual intervention.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values resolve against this snapshot. The IaC repository lives at `~/homelab-iac`.

### Comparison with Homelab Peers

| Node | Role | GPU | Drift |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | present |

Maynard is the only node in the homelab with zero drift, making it the most reliably configured machine. The AGX Orin, by contrast, is currently unreachable with drift present.

### Upgrade Path

With two empty DIMM slots and a 64 GB maximum capacity, memory can be expanded from 16 GB to 64 GB by populating ChannelA-DIMM1 and ChannelB-DIMM1. The GTX 1080 Ti's 11 GB VRAM constrains model size to the 7B parameter class; larger models would require a GPU upgrade or offloading to the AGX Orin.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code—managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name—the complete domain address of a host (e.g., `maynard.local`) |
| **DIMM** | Dual In-line Memory Module—a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the memory standard used here |
| **MT/s** | Mega Transfers per second—memory speed rating |
| **VRAM** | Video RAM—memory on a GPU, critical for model size limits |
| **Drift** | Mismatch between defined intent and detected reality; zero drift = perfect alignment |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system |
| **Bare-metal** | Running directly on hardware without a hypervisor or VM |
| **Tier-1-fast-tactician** | Homelab role: low-latency, quick-response inference node |
| **Code-scout** | Planned role: automated code review/scanning agent |
| **LLM** | Large Language Model—AI model for text generation and completion |
| **YAML** | Yet Another Markup Language—human-readable config file format |
| **Schema version** | Version tag on a config file ensuring parsers handle structure correctly |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:52 AM EST.*
