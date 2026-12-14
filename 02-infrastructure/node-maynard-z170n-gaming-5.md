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
| Model loaded | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start automatically on boot. Detection confirms it is currently **running** on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The **code-scout** role is listed under `future` and is excluded from drift calculations per the schema's state semantics.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery process has confirmed that the node is reachable, the service is running, and the correct model is loaded.

## Deployment & Wiring

### Network & Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM port | 8080 |

All endpoint values are resolved at runtime from `~/homelab-iac/inventory.json`. The node is registered (`registered: true`), meaning it participates in automated discovery and drift detection.

### Systemd & Init

The node's init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}`. The `llama-server` service runs as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`) with `state: enabled`, ensuring it starts on boot without manual intervention.

### Docker Status

Docker availability is declared via `${INVENTORY.maynard-Z170N-Gaming-5.docker}`. The node's role as `bare-metal-inference` indicates it runs inference workloads directly on hardware rather than in containers, though Docker may still be present for other workloads.

### Hardware Detail File

A dedicated hardware profile exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—providing a ground-truth reference for hardware audits and capacity planning.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, this node has room to grow from its current 16 GB to up to 48 GB additional RAM. This would support larger models or multiple concurrent model loads, potentially enabling the planned **code-scout** role without requiring new hardware.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a node on the network |
| **DIMM** | Dual In-line Memory Module—a standard RAM stick form factor |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the memory type used on this board |
| **MT/s** | Mega Transfers per second—memory speed rating |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **IaC** | Infrastructure as Code—managing infrastructure through declarative config files |
| **LLM** | Large Language Model—AI model for text generation and completion |
| **RAG** | Retrieval-Augmented Generation—technique combining retrieval with generation |
| **SSD** | Solid-State Drive—non-volatile storage with no moving parts |
| **Systemd** | The init system and service manager used on most modern Linux distributions |
| **Tier-1-fast-tactician** | Role designation for a node optimized for fast, low-latency inference |
| **Bare-metal** | Running software directly on hardware without a hypervisor or container layer |
| **Code-scout** | Planned future role for automated code review or scouting workflows |
| **x86_64** | 64-bit instruction set architecture used by Intel and AMD processors |

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:10 AM EST.*
