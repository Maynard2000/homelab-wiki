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

The service is defined with `state: enabled` in the IaC, meaning it should start automatically on boot. Detection confirms it is currently **running** on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

Roles follow the homelab's three-state model:

| State | Roles |
|-------|-------|
| Defined (intent) | `tier-1-fast-tactician`, `bare-metal-inference` |
| Detected (reality) | `tier-1-fast-tactician`, `bare-metal-inference` |
| Future (planned) | `code-scout` |

Defined and detected roles match perfectly—no drift. The `code-scout` role is future-only and excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the node's observed state matches the operator-authored intent exactly. This is the target state for all homelab nodes.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103` on the homelab LAN. SSH port and FQDN are resolved from `inventory.json` at deploy time via template variables. The node is marked `registered: true`, confirming it is actively tracked by the discovery pipeline.

### systemd Service

The `llama-server` service runs as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the profile portable across environments. The service is set to `enabled`, ensuring it starts on boot without manual intervention.

### Hardware Detail File

A dedicated hardware YAML file exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, DIMM slot population, memory speeds—that are too granular for the main profile but essential for hardware-aware automation and capacity planning.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All `${INVENTORY.*}` references resolve against this snapshot, ensuring reproducible deployments.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum, this node has headroom for additional RAM. The GTX 1080 Ti (11 GB VRAM) comfortably hosts the current 7B-parameter model. Upgrading to larger models would require either quantization strategies or a GPU swap.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick plugged into the motherboard |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the standard RAM type for this platform |
| **MT/s** | Mega Transfers per second — memory speed metric; higher is faster |
| **VRAM** | Video RAM — memory on the GPU, critical for loading large AI models |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **drift** | The difference between what you declared (intent) and what's actually running (reality) |
| **tier-1-fast-tactician** | Homelab role label for a low-latency, quick-response inference node |
| **bare-metal-inference** | Running AI models directly on hardware without containerization overhead |
| **code-scout** | Planned future role for automated code review and scouting tasks |
| **quantization** | Reducing model precision (e.g., 16-bit → 4-bit) to fit larger models in limited VRAM |
| **YAML** | Yet Another Markup Language — human-readable config format used throughout the homelab |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with external knowledge retrieval |

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:57 AM EST.*
