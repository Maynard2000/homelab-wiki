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

The service is defined with a templated unit name and port, resolved at runtime from the inventory. Detection confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the state semantics in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |

This node is fully converged: what the operator declared matches what the machine reports.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API port | 8080 |

All endpoint values are resolved from `~/homelab-iac/inventory.json` at playbook execution time. The node is reachable and registered (`registered: true`).

### Systemd Service

The `llama-server` service is managed as a systemd unit (the node's init system is referenced via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit is set to `enabled`, meaning it starts on boot. The service binds to port 8080 and serves the `qwen2.5-coder-7b` GGUF model via llama.cpp's built-in HTTP server.

### IaC Repository Structure

```
~/homelab-iac/
├── inventory.json              # Runtime variable resolution
├── profile_infra.yaml          # Node declarations & drift tracking
└── hardware/
    └── maynard-z170n-gaming-5.yaml  # Hardware discovery snapshot
```

The hardware YAML captures low-level system facts (DMI data, memory slot population, BIOS version) from discovery. The `profile_infra.yaml` consumes these facts and layers operator-defined intent on top—roles, services, and expected state.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, memory can be doubled or quadrupled without replacing existing modules. The GTX 1080 Ti (11 GB VRAM) comfortably fits the 7B-parameter coder model; larger models would require quantization or offloading.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code—managing systems through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix |
| **GGUF** | A binary format for storing quantized language models, used by llama.cpp |
| **DIMM** | Dual In-line Memory Module—a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the memory standard used here |
| **MT/s** | Mega Transfers per second—memory speed metric |
| **VRAM** | Video RAM—memory on a GPU, critical for model inference |
| **Drift** | Discrepancy between declared intent (defined) and observed reality (detected) |
| **Tier-1-fast-tactician** | Homelab role designation: a low-latency, quick-response inference node |
| **Bare-metal inference** | Running model inference directly on hardware without containerization overhead |
| **Code-scout** | Planned future role for automated code review/scouting workflows |
| **Systemd** | The init system and service manager for most modern Linux distributions |
| **llama-server** | The HTTP server built into llama.cpp that serves GGUF models via an OpenAI-compatible API |
| **qwen2.5-coder-7b** | A 7-billion-parameter language model fine-tuned for code generation by Alibaba's Qwen team |
| **DMI** | Desktop Management Interface—standard for reporting hardware identity (vendor, board, BIOS) |
| **Schema version** | A version tag on config files ensuring parsers handle structure correctly |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:35 AM EST.*
