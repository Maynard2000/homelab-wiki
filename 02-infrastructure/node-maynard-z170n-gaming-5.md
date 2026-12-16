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
| Model | `qwen2.5-coder-7b` |

The service is defined with a templated unit name and port, resolved at deploy time from the inventory. The detected state confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the machine's observed reality matches the operator-authored intent exactly. The loaded model on port 8080 (`qwen2.5-coder-7b`) matches the declared service configuration.

### Hardware Detail File

A dedicated hardware YAML file exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—discovered from the machine itself. It serves as the ground-truth hardware reference that feeds into inventory resolution.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM Port | 8080 |

All endpoint values are templated from `inventory.json`, allowing a single source of truth for addressing across playbooks and service configs.

### Systemd Unit

The `llama-server` service runs as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit is declared with `state: enabled`, meaning it starts on boot. The detected state confirms it is currently `running`.

### Inventory Resolution

The node's configuration relies on the `inventory.json` file located at `~/homelab-iac/inventory.json`. The `profile_infra.yaml` schema version is `1.0`, with an inventory snapshot timestamp of `2026-12-03T13:50:21Z`. All `${INVENTORY.*}` references resolve against this JSON file at playbook execution time.

### Registration

The node is marked `registered: true` in `profile_infra.yaml`, meaning it is actively tracked by the homelab's discovery and drift-detection pipeline. It is not a placeholder or decommissioned entry.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node has headroom for memory upgrades. The current 16 GB configuration is sufficient for the 7B-parameter `qwen2.5-coder` model on the GTX 1080 Ti (11 GB VRAM), but additional system RAM could support larger models or multi-model serving if the `code-scout` role materializes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix (e.g., `maynard-Z170N-Gaming-5.home.lan`). |
| **DIMM** | Dual In-line Memory Module—a standard RAM stick form factor used in desktop/server motherboards. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM—the memory standard used on this board. |
| **MT/s** | Mega Transfers per second—measures memory bandwidth; higher is faster. |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware before the OS boots. |
| **x86_64** | 64-bit instruction set architecture used by Intel and AMD desktop CPUs. |
| **VRAM** | Video RAM—memory on a GPU, used for model weights and inference buffers. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **drift** | The difference between defined (intended) state and detected (actual) state of a node. Zero drift means perfect alignment. |
| **tier-1-fast-tactician** | A role designation for a node optimized for fast, low-latency inference—typically smaller models on capable GPUs. |
| **bare-metal-inference** | Running inference directly on hardware without containerization or virtualization overhead. |
| **code-scout** | A planned future role for automated code review, analysis, or scouting workflows. |
| **IaC** | Infrastructure as Code—managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **YAML** | Yet Another Markup Language—a human-readable data serialization format

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:43 AM EST.*
