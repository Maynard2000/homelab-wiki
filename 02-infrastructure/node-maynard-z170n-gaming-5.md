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

The service is defined with a templated unit name and port, resolved at runtime from the inventory. Detection confirms the service is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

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
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

This node is fully compliant: operator intent matches observed reality with no discrepancies.

## Deployment & Wiring

### Network & Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM port | 8080 (detected) |

All endpoint values are templated from `inventory.json`, keeping the infrastructure profile portable across environments.

### Systemd Service

The `llama-server` service runs as a systemd unit (state: `enabled`), meaning it starts automatically on boot. The unit name is resolved from inventory at deploy time. The service listens on port **8080** and serves the `qwen2.5-coder-7b` GGUF model via llama.cpp's built-in HTTP server.

### Hardware Detail File

A dedicated hardware YAML file exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a hardware inventory layer separate from the service/role definitions in `profile_infra.yaml`.

### Registration

The node is marked `registered: true` in `profile_infra.yaml`, confirming it is an active, managed member of the homelab fleet. It is discovered by the IaC tooling and its state is periodically reconciled against the defined intent.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, this node has headroom for additional RAM. The current 16 GB configuration is sufficient for the 7B-parameter model but could support larger models if memory is upgraded. The GTX 1080 Ti (11 GB VRAM) is the primary constraint on model size for GPU-accelerated inference.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp for storing quantized models |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference |
| **VRAM** | Video RAM — memory on a GPU card; limits how large a model can fit for GPU inference |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick that plugs into a motherboard slot |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the standard RAM type for this platform |
| **MT/s** | Mega Transfers per second — measures memory data rate |
| **BIOS** | Basic Input/Output System — low-level firmware that initializes hardware before the OS boots |
| **Drift** | The difference between what's *defined* (intended config) and what's *detected* (actual state) |
| **Tier-1-fast-tactician** | Role label meaning this node handles quick, latency-sensitive inference tasks |
| **Bare-metal inference** | Running AI models directly on hardware without containerization or virtualization |
| **Code-scout** | Planned future role for automated code review or code-quality analysis |
| **Systemd** | The init system and service manager for most modern Linux distributions |
| **llama-server** | The HTTP server built into llama.cpp that serves GGUF models via an API |
| **qwen2.5-coder-7b** | A 7-billion-parameter language model fine-tuned for code tasks, from Alibaba's Qwen family |
| **x86_64** | The 64-bit CPU architecture used by Intel and AMD desktop processors |
| **Inventory** | A JSON file (`inventory.json`) holding per-node facts that templates reference at deploy time |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:02 PM EST.*
