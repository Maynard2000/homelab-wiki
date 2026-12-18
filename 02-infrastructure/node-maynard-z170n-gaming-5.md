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
| Unit file | `${INVENTORY...services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with a templated port and unit reference in the IaC manifest, while discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is listed under future and is excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the machine's observed state matches the operator-authored intent exactly.

## Deployment & Wiring

### Network & Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM port | 8080 (detected) |

All endpoint values are resolved at runtime from `inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Service

The `llama-server` service is managed as a systemd unit (referenced via the templated `unit` field). It is set to `enabled`, meaning it starts on boot. The init system for this node is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}` in the inventory.

### IaC Repository Structure

The node's configuration lives across two files in `~/homelab-iac`:

1. **`profile_infra.yaml`** — Declares the node's roles, services, hardware specs, and drift status. Uses template variables for environment-specific values.
2. **`hardware/maynard-z170n-gaming-5.yaml`** — Stores low-level hardware discovery data: memory slot details, BIOS version, board vendor, and DIMM part numbers.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All `${INVENTORY.*}` references resolve against this snapshot.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node has headroom to double or quadruple its current 16 GB RAM. This would support larger models or additional concurrent inference workloads as the `code-scout` role materializes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the RAM standard used here |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot |
| **systemd** | The default init system and service manager on most modern Linux distros |
| **drift** | The difference between declared intent (defined) and observed reality (detected) |
| **tier-1-fast-tactician** | Homelab role: a low-latency, quick-response inference node for time-sensitive tasks |
| **bare-metal-inference** | Running AI models directly on hardware without containerization overhead |
| **code-scout** | Planned future role: automated code review or scouting workflows |
| **llama-server** | A lightweight HTTP server for running GGUF-format language models locally |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-focused language model from the Qwen family |
| **GGUF** | A model file format optimized for CPU/GPU inference with llama.cpp |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with external knowledge retrieval |
| **schema_version** | A versioning field ensuring config files are parsed with the correct rules |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:33 PM EST.*
