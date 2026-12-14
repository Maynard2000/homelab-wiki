# Compute Node: maynard-Z170N-Gaming-5

## Purpose & Architecture

`maynard-Z170N-Gaming-5` (`192.168.1.103`) is a bare-metal inference node serving as the homelab's **tier-1-fast-tactician**. It delivers low-latency language model responses optimized for code generation and completion tasks. A planned future role as **code-scout** suggests expansion into automated code review or scouting workflows.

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

### Roles

- **Defined & Detected**: `tier-1-fast-tactician`, `bare-metal-inference`
- **Future**: `code-scout`

The node is registered, active, and shows **zero drift** between defined intent and detected reality.

## Configuration & Components

### Infrastructure Definition

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM, OS, init system, and Docker status.

### Service Definition

| Property | Defined | Detected |
|----------|---------|----------|
| Service | llama-server | llama-server |
| Port | (from inventory) | 8080 |
| Unit | (from inventory) | — |
| State | enabled | running |
| Model | — | qwen2.5-coder-7b |

The node runs a single service: **llama-server**, an OpenAI-compatible inference endpoint. It is configured as a systemd unit (state: `enabled`) and is currently running on port `8080`, serving the `qwen2.5-coder-7b` model. The loaded model is confirmed at `:8080 -> qwen2.5-coder-7b`.

### Hardware Detail File

A dedicated hardware profile lives at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts discovered by hardware probing: vendor strings, BIOS version/date, full DIMM slot inventory with part numbers and speeds, and CPU identification. It serves as the ground-truth reference for physical hardware state, separate from the role/service definitions in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |

All defined roles match detected roles. The service definition aligns with the running state. No remediation is needed.

## Deployment & Wiring

### Network & Access

| Attribute | Value |
|-----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | (from inventory) |
| FQDN | (from inventory) |
| Inference Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. SSH access is configured via the inventory-defined port. The inference API listens on port `8080`, providing an OpenAI-compatible endpoint for downstream consumers (e.g., `raphael-rag` on `agx-orin`).

### Systemd Service

The `llama-server` service is managed as a systemd unit with state `enabled`, meaning it starts automatically on boot. The unit name is templated from inventory (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`), keeping the declaration DRY and environment-aware.

### Model Loading

The node currently serves `qwen2.5-coder-7b` — a 7-billion parameter model fine-tuned for code tasks. This aligns with the node's `tier-1-fast-tactician` role: a smaller, fast model suited for rapid code completion rather than deep reasoning. The model runs on the GTX 1080 Ti's GPU, leveraging CUDA acceleration.

### IaC Integration

The node participates in the homelab's Infrastructure-as-Code pipeline:

1. **Inventory** (`inventory.json`) holds machine-specific values (IP, ports, RAM, OS).
2. **Hardware profile** (`hardware/maynard-z170n-gaming-5.yaml`) captures discovered hardware facts.
3. **Profile** (`profile_infra.yaml`) declares roles, services, and expected state.
4. **Drift detection** compares defined vs. detected state — currently clean.

This separation ensures hardware discovery, intent declaration, and runtime observation remain independent concerns.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|------|---------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current standard RAM type |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **FQDN** | Fully Qualified Domain Name — complete hostname with domain suffix |
| **GPU** | Graphics Processing Unit — parallel processor used for AI acceleration |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's GPU computing platform |
| **systemd** | Linux init system and service manager |
| **drift** | Mismatch between declared intent and observed reality |
| **bare-metal** | Running directly on hardware without a hypervisor or VM |
| **tier-1-fast-tactician** | Homelab role: fast, low-latency inference for quick tasks |
| **code-scout** | Planned role: automated code review/scouting workflows |
| **llama-server** | Lightweight OpenAI-compatible LLM inference server |
| **qwen2.5-coder-7b** | A 7B-parameter Qwen model specialized for code generation |
| **RAG** | Retrieval-Augmented Generation — combining LLMs with document retrieval |
| **YAML** | YAML Ain't Markup Language — human-readable config format |

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:34 PM EST.*
