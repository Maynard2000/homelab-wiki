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
| Model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is currently **running** on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no role drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |
| Loaded models | `:8080` → `qwen2.5-coder-7b` |

Zero drift means the node's observed state matches the operator-authored intent exactly. This is the target state for all homelab nodes.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—providing a ground-truth hardware inventory separate from the role/service declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. The `llama-server` API is exposed on port 8080, following the same convention used across the homelab (e.g., `agx-orin` also serves `llama-server` on 8080).

### Systemd Unit

The service unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`. Based on the pattern used by other nodes (e.g., `llama-server.service` on `agx-orin`), the unit is likely `llama-server.service`. It is set to `enabled`, ensuring automatic startup on boot.

### IaC Integration

The node participates in the homelab's Infrastructure-as-Code pipeline:

1. **Inventory source**: `~/homelab-iac/inventory.json` provides runtime values (IP, RAM, OS, etc.)
2. **Profile declaration**: `profile_infra.yaml` defines roles, services, and expected state
3. **Hardware record**: `hardware/maynard-z170n-gaming-5.yaml` stores discovered hardware facts
4. **Drift detection**: Automated discovery compares `defined` vs. `detected` state; currently zero drift

The `registered: true` flag confirms the node is actively managed by the IaC toolchain.

### GPU Considerations

The GTX 1080 Ti (Pascal architecture, 11 GB VRAM) is the sole accelerator. This constrains model size to approximately 7B parameters at Q4 quantization—consistent with the currently loaded `qwen2.5-coder-7b`. The 16 GB system RAM further limits offloading strategies; upgrading to 32 GB (filling the two empty DIMM slots) would enable larger models or KV-cache expansion.

### Comparison with Homelab Peers

| Node | Role | GPU | Model |
|------|------|-----|-------|
| `maynard` (`.103`) | tier-1-fast-tactician | GTX 1080 Ti | qwen2.5-coder-7b |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | Qwen4-35B-A3B |

`maynard` handles fast, tactical code tasks while `agx-orin` serves as the deeper reasoning node with a larger model.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **KV-cache** | Key-Value cache — GPU memory used to store attention keys/values during inference; larger cache allows longer context |
| **LLM** | Large Language Model — AI model capable of text generation, code completion, and reasoning |
| **MT/s** | Mega Transfers per second — memory speed metric; higher is faster |
| **Q4** | 4-bit quantization — compressing model weights to 4 bits to reduce VRAM usage at minor quality cost |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **Systemd** | Init system and service manager for Linux; controls which services start on boot |
| **VRAM** | Video RAM — memory on a GPU; determines maximum model size that fits on-card

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:04 PM EST.*
