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

The service is defined with a templated unit name and port, resolved at runtime from the inventory. The detected state confirms the service is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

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

This node is the homelab's gold standard for configuration hygiene: intent matches reality with zero deviation.

## Deployment & Wiring

### Network Endpoints

| Endpoint | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API Port | 8080 |

All endpoint values except the LLM port are templated from `inventory.json`, allowing centralized management. The LLM service port is detected at **8080** and matches the standard `llama-server` binding.

### Systemd Service

The `llama-server` runs as a systemd unit (the node's init system is referenced via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit is set to `enabled`, meaning it starts automatically on boot. The service serves the OpenAI-compatible API on port 8080, making it consumable by downstream tools and orchestrators in the homelab.

### Hardware Data Source

Detailed hardware specs (memory slots, BIOS version, board vendor) are captured in `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file is populated by hardware discovery and serves as the ground truth for physical-layer auditing. The `profile_infra.yaml` references this data indirectly through inventory templates.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, this node can be upgraded to 64 GB by populating ChannelA-DIMM1 and ChannelB-DIMM1 with matching DDR4 modules. This would enable serving larger models or running multiple models concurrently. The GTX 1080 Ti (11 GB VRAM) remains the primary constraint for model size—`qwen2.5-coder-7b` fits comfortably within its memory budget.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a node on the network (e.g., `maynard.homelab.local`). |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware at boot before the OS loads. |
| **DDR4** | Double Data Rate 4 SDRAM—current-generation (at this platform's era) memory standard offering higher bandwidth than DDR3. |
| **DIMM** | Dual In-line Memory Module—the physical RAM stick inserted into motherboard slots. |
| **MT/s** | Mega Transfers per second—memory speed metric; 2133 MT/s means 2133 million data transfers per second. |
| **VRAM** | Video RAM—dedicated memory on a GPU, critical for loading large model weights. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Unit** | A systemd configuration file describing a service, mount, timer, or other system resource. |
| **Drift** | The difference between *defined* intent (what the config says should be) and *detected* reality (what discovery finds). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | Homelab role designation for a node optimized for speed and low-latency inference rather than deep reasoning. |
| **Bare-metal inference** | Running model inference directly on physical hardware without containerization or virtualization overhead. |
| **Code-scout** | Planned future role for automated code review, linting, or scouting workflows. |
| **IaC** | Infrastructure as Code—managing infrastructure through declarative config files rather than manual setup. |
| **Inventory** | The `inventory.json` file holding per-node facts (IP, RAM, OS, etc.) referenced by templates across the IaC repo. |
| **llama-server** | A lightweight HTTP server that runs GGUF-format language models and exposes an OpenAI-compatible API. |
| **GGUF** | A model file format optimized for efficient inference with llama.cpp-based runtimes. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:47 AM EST.*
