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
| Service name | llama-server |
| Port | 8080 |
| Unit | Templated via inventory |
| State (defined) | enabled |
| State (detected) | running |
| Model | qwen2.5-coder-7b |

The service is defined with `state: enabled` in the infrastructure profile, meaning it should start automatically on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the homelab's state semantics.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the machine's observed reality matches the operator-authored intent exactly. The loaded model on port 8080 (`qwen2.5-coder-7b`) matches the detected service definition.

### Hardware Detail File

A dedicated hardware YAML file exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—providing a ground-truth hardware inventory separate from the role/service declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`. The resolved IP is `192.168.1.103`.

### Systemd Service

The `llama-server` service is managed as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). It is set to `enabled`, ensuring it starts on boot. The service listens on port **8080** and serves the `qwen2.5-coder-7b` GGUF model.

### GPU Dependency

The node relies on the NVIDIA GeForce GTX 1080 Ti for model inference. The 11 GB VRAM on this card is sufficient to host a 7B-parameter model at quantized precision, making it well-suited for the fast-tactician role where latency matters more than model size.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values resolve against this snapshot. Any changes to the node's IP, SSH port, or service configuration require updating `inventory.json` and re-running discovery to refresh detected state.

### Registration

The node is marked `registered: true` in `profile_infra.yaml`, meaning it is an active, tracked member of the homelab fleet. Unregistered nodes (like `agx-orin` in the current snapshot) are excluded from active monitoring.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `maynard.local`). |
| **GGUF** | A binary file format for storing quantized large language models, used by llama.cpp and llama-server. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup. |
| **LLM** | Large Language Model — an AI model trained on text data to generate and complete language. |
| **MT/s** | Mega Transfers per second — measures memory data rate; 2133 MT/s is standard DDR4-2133 speed. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define how services start. |
| **VRAM** | Video RAM — memory on a graphics card; determines how large a model can fit on the GPU. |
| **Zero drift** | A state where the operator's defined intent perfectly matches what is actually running on the machine. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for quick, low-latency inference responses. |
| **Bare-metal inference** | Running AI models directly on physical hardware rather than in a container or VM. |
| **Code-scout** | A planned future role for automated code review or code-quality scouting workflows. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick that plugs into a motherboard slot. |
| **Unit** | In systemd, a unit file defines a service, mount, timer, or other system resource. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:19 PM EST.*
