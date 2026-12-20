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
| Model loaded | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is recorded as `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |

This node is fully converged. Every defined attribute matches observed reality.

## Deployment & Wiring

### Network & Access

| Endpoint Property | Source |
|-------------------|--------|
| IP Address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API Port | 8080 |

All endpoint values resolve from `~/homelab-iac/inventory.json`. The node is reachable on the local network at `192.168.1.103` and exposes its inference API on port 8080.

### Systemd Integration

The `llama-server` service runs as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the profile DRY and environment-aware. The service is set to `enabled`, ensuring it starts automatically on boot without manual intervention.

### Hardware Detail File

A dedicated hardware YAML file exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers, and speeds—providing a ground-truth hardware inventory separate from the role/service definitions in `profile_infra.yaml`.

### Registration & Discovery

The node is marked `registered: true`, meaning it is actively tracked by the homelab's discovery and drift-detection pipeline. The `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) reflects the last time the full infrastructure state was captured.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, this node has headroom for a memory upgrade (potentially doubling to 32 GB) without replacing existing modules. The GTX 1080 Ti provides 11 GB of [VRAM](/glossary#vram), which comfortably fits the current 7B-parameter model. Larger models would require quantization or offloading.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a node on the network. |
| **VRAM** | Video RAM—memory on a GPU used for model weights and inference buffers. |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware at boot. |
| **DIMM** | Dual In-line Memory Module—a standard RAM stick form factor. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the memory standard used here. |
| **MT/s** | Mega Transfers per second—memory speed metric (often loosely called MHz). |
| **Drift** | The difference between defined intent and detected reality in IaC. |
| **IaC** | Infrastructure as Code—managing infrastructure through declarative config files. |
| **Systemd** | The init system and service manager on most modern Linux distributions. |
| **Tier-1-fast-tactician** | Role label for a node optimized for fast, low-latency inference. |
| **Bare-metal inference** | Running model inference directly on hardware without containerization. |
| **Code-scout** | Planned future role for automated code review/scouting workflows. |
| **LLM** | Large Language Model—the AI model class served by `llama-server`. |
| **7B** | 7 billion parameters—a measure of model size; smaller models run faster. |
| **Quantization** | Reducing model precision (e.g., to 4-bit) to fit smaller memory. |
| **DRY** | Don't Repeat Yourself—a design principle favoring templating over duplication. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:17 AM EST.*
