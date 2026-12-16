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
| Model loaded | `qwen2.5-coder-7b` |

The service is defined with a templated unit name and port, resolved at runtime from the inventory. Detection confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the homelab's state semantics.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

This node is fully converged. The operator's declared intent matches machine-observed reality across all dimensions: registration, roles, services, and model loading.

## Deployment & Wiring

### Network & Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API port | 8080 |

All endpoint values are resolved from `~/homelab-iac/inventory.json` at deployment time, keeping the profile declarative and environment-agnostic.

### Systemd Service

The `llama-server` unit is declared with `state: enabled`, meaning it starts on boot via systemd. The unit file name itself is templated (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`), allowing per-node customization without editing the profile directly. The node's init system is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`, confirming systemd as the expected init on this x86_64 platform.

### Model Serving

The node serves `qwen2.5-coder-7b` on port 8080 via `llama-server`. This is a 7-billion parameter quantized model optimized for code tasks, fitting comfortably within the GTX 1080 Ti's 11 GB VRAM. The loaded model is confirmed in the `status.loaded_models` field:

```
:8080 -> qwen2.5-coder-7b
```

### Hardware YAML

Detailed hardware specs (memory slots, BIOS version, board vendor) are maintained in `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures machine-discovered facts and serves as the ground truth for hardware inventory, separate from the role/service declarations in `profile_infra.yaml`.

### Docker Status

Docker availability is templated via `${INVENTORY.maynard-Z170N-Gaming-5.docker}`. The node's primary inference workload runs bare-metal (as indicated by the `bare-metal-inference` role), so Docker is not required for the core service but may be available for auxiliary workloads.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, this node supports upgrading to 32 GB or 64 GB of DDR4 RAM. The existing G.Skill modules are rated for 3200 MT/s but are clocked at 2133 MT/s by the Z170 platform—a known limitation of Skylake-era memory controllers on non-Z170-optimized BIOS configurations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `maynard.local`) |
| **VRAM** | Video RAM — memory on a GPU, used for model weights and inference buffers |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware before the OS boots |
| **DDR4** | Double Data Rate 4 SDRAM — current-generation (pre-DDR5) system memory standard |
| **MT/s** | Mega Transfers per second — measures memory bandwidth/speed |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **systemd** | The default init system and service manager on most modern Linux distributions |
| **init** | Initialization system — the first process started at boot that manages all other services |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files |
| **drift** | Divergence between declared intent (defined) and observed reality (detected) |
| **bare-metal** | Running software directly on hardware without a hypervisor or container layer |
| **tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node |
| **code-scout** | Planned future role for automated code

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:40 AM EST.*
