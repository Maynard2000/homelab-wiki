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
| Unit file | `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Loaded model | `qwen2.5-coder-7b` |

The service is defined as a systemd unit (templated via inventory) and set to `enabled`, ensuring it starts on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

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
| Drift | **none** |

This node is fully converged. The operator's intent matches the machine's observed reality across all dimensions: roles, services, and overall status.

## Deployment & Wiring

### Network & Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM service port | 8080 |

All endpoint values are resolved at runtime from `~/homelab-iac/inventory.json`. The node is registered (`registered: true`), meaning discovery and monitoring systems actively track it.

### Systemd Service

The `llama-server` service runs as a systemd unit. The unit file path is templated via inventory (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`), keeping the profile portable across environments. The service is set to `enabled` state, guaranteeing persistence across reboots without manual intervention.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—providing a hardware-level source of truth separate from the role/service definitions in `profile_infra.yaml`.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values resolve against this snapshot, ensuring consistency between the IaC definitions and the node's actual configuration at the time of capture.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, this node has headroom for memory upgrades. The GTX 1080 Ti (11 GB VRAM) comfortably hosts the current 7B-parameter model. The planned `code-scout` role may require additional services or model variants, but no future services are currently defined (`future: []` in the services block).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing systems through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick plugged into the motherboard |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the current standard RAM type for this platform |
| **MT/s** | Mega Transfers per second — measures memory data rate |
| **VRAM** | Video RAM — memory on a GPU, used for model weights and inference buffers |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **drift** | The gap between what is defined (intent) and what is detected (reality) on a node |
| **tier-1-fast-tactician** | A role designation for a node optimized for fast, low-latency inference responses |
| **bare-metal-inference** | Running AI models directly on hardware without containerization or virtualization |
| **code-scout** | A planned future role for automated code review or code-quality scouting tasks |
| **llama-server** | The inference server binary (from llama.cpp) that serves GGUF-format language models via an API |
| **GGUF** | A model file format optimized for llama.cpp inference |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-focused language model from the Qwen 2.5 family |
| **inventory.json** | The central JSON file storing per-node facts (IP, RAM, OS, etc.) referenced by templates |
| **profile_infra.yaml** | The master YAML declaring all nodes, their roles, services, and drift status |
| **schema_version** | A version tag on the profile file ensuring parsers handle the structure correctly |

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:09 AM EST.*
