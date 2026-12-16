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

The service is defined once in the `services.defined` block and confirmed by discovery in `services.detected`. The unit name is templated from inventory, allowing the systemd unit file path to be managed centrally rather than hardcoded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no drift. The `code-scout` role is listed under `future` and is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the machine's observed state aligns perfectly with operator-authored intent. Discovery scans confirm the expected service is running on the expected port with the expected model loaded.

## Deployment & Wiring

### Network & Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → `192.168.1.103` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API port | 8080 |

All endpoint values resolve from `~/homelab-iac/inventory.json` at profile parse time. The node is registered (`registered: true`), meaning it participates in automated discovery and drift detection.

### Systemd Service

The `llama-server` service runs as a systemd unit (state: `enabled`, meaning it starts on boot). The unit file path is templated via inventory. The service exposes an OpenAI-compatible API on port 8080, serving the `qwen2.5-coder-7b` GGUF model.

### Hardware Inventory File

A dedicated hardware profile exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, DIMM slot population, and part numbers—providing the physical-layer ground truth that complements the logical service definitions in `profile_infra.yaml`.

### IaC Repository Structure

```
~/homelab-iac/
├── inventory.json              # Central inventory (IPs, ports, RAM, OS)
├── profile_infra.yaml          # Node roles, services, drift status
└── hardware/
    └── maynard-z170n-gaming-5.yaml  # Physical hardware specs
```

The separation of concerns is clean: `inventory.json` holds raw facts, `profile_infra.yaml` declares intent and tracks drift, and the hardware YAML captures physical discovery data.

### Future Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node has headroom for additional RAM. The planned `code-scout` role would likely require either a larger model or additional context window capacity—both of which benefit from increased memory. The GTX 1080 Ti (11 GB VRAM) currently hosts the 7B parameter coder model comfortably.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing systems through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.homelab.local`) |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp for quantized model weights |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the memory standard used on this board |
| **MT/s** | Mega Transfers per second — memory speed rating |
| **VRAM** | Video RAM — memory on a GPU, critical for model inference |
| **Drift** | The difference between defined intent and detected reality; zero drift means perfect alignment |
| **Tier-1-fast-tactician** | Role label indicating a low-latency, quick-response inference node for time-sensitive tasks |
| **Bare-metal inference** | Running model inference directly on hardware without containerization overhead |
| **Code-scout** | Planned future role for automated code review or code quality scouting |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system |
| **llama-server** | The HTTP server component of llama.cpp that serves GGUF models via an API |
| **qwen2.5-coder-7b** | A 7-billion parameter language model fine-tuned for code generation by Alibaba's Qwen team |
| **x86_64** | The 64-bit CPU architecture used by Intel and AMD desktop processors |
| **Inventory** | The central JSON file (`inventory

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:41 AM EST.*
