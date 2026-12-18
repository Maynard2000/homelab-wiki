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

The service is defined as **enabled** in the infrastructure profile and detected as **running** on port 8080. The loaded model is confirmed as `qwen2.5-coder-7b` serving on `:8080`.

### Roles

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

This node is fully converged. The operator's declared intent matches the machine-observed reality with no discrepancies.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103`. SSH port and FQDN are managed through `inventory.json` and templated into the infrastructure profile. The node is **registered: true**, meaning it is actively tracked by the homelab's discovery and monitoring pipeline.

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (the unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The service state is set to **enabled**, ensuring it starts on boot.

### Hardware Detail File

A dedicated hardware YAML file exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level hardware discovery data including:

- System vendor and product name (Gigabyte Z170N-Gaming 5)
- BIOS version and date (F5, 04/25/2016)
- Full DIMM slot inventory with manufacturer codes, part numbers, and speeds

This file serves as the ground-truth hardware reference, separate from the role/service definitions in `profile_infra.yaml`.

### Inventory Source

All templated values resolve from `~/homelab-iac/inventory.json`. The current inventory snapshot is dated **2026-12-03T13:50:21Z**. The IaC repository lives at `~/homelab-iac`.

### Expansion Notes

- **RAM**: Two empty DIMM slots (ChannelA-DIMM1, ChannelB-DIMM1) allow up to 64 GB total. Adding matched pairs would improve model-serving headroom.
- **GPU**: The GTX 1080 Ti (11 GB VRAM) is the primary accelerator. The 7B parameter coder model fits comfortably; larger models would require quantization or offloading.
- **Future role**: The `code-scout` designation implies potential additional services or model endpoints beyond the current single `llama-server` instance.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current standard RAM type |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **VRAM** | Video RAM — memory on a GPU, critical for model inference |
| **systemd** | Linux init system and service manager; handles starting/stopping services |
| **drift** | Discrepancy between declared intent (defined) and observed reality (detected) |
| **tier-1-fast-tactician** | Homelab role: low-latency, quick-response inference node |
| **bare-metal-inference** | Running AI models directly on hardware without containerization |
| **code-scout** | Planned role for automated code review/scouting workflows |
| **llama-server** | A lightweight HTTP server for running LLMs locally (part of llama.cpp ecosystem) |
| **qwen2.5-coder-7b** | A 7-billion parameter language model fine-tuned for code tasks by Alibaba's Qwen team |
| **YAML** | Yet Another Markup Language — human-readable config file format |
| **RAG** | Retrieval-Augmented Generation — technique combining LLMs with external knowledge retrieval |

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:20 AM EST.*
