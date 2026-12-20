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
| Service name | llama-server |
| Port | 8080 |
| Unit | Templated via inventory |
| State | enabled |
| Model | qwen2.5-coder-7b |

The service is defined with `state: enabled`, meaning it starts on boot. Detection confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the machine's observed state matches the operator-authored intent exactly. The loaded model on port 8080 (`qwen2.5-coder-7b`) matches the detected service definition.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—providing a hardware-level inventory that complements the role/service definitions in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM Port | 8080 |

All endpoint values are resolved at runtime from `inventory.json`. The node is reachable on the local network at `192.168.1.103`.

### Systemd Service

The `llama-server` service is managed as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the unit file name to be changed centrally in inventory without editing the profile.

The service is set to `enabled`, ensuring it starts automatically at boot. Detection confirms it is in a `running` state.

### Model Serving

The node serves `qwen2.5-coder-7b` via `llama-server` on port 8080. This is a 7-billion parameter quantized model specialized for code tasks, fitting comfortably within the GTX 1080 Ti's 11 GB VRAM. The model is loaded and actively serving inference requests.

### IaC Integration

The node participates in the homelab's Infrastructure-as-Code pipeline:

1. **Inventory source:** `~/homelab-iac/inventory.json` provides runtime values (IP, RAM, OS, ports).
2. **Profile declaration:** `profile_infra.yaml` defines roles, services, and expected state.
3. **Hardware record:** `homelab-iac/hardware/maynard-z170n-gaming-5.yaml` stores physical hardware facts.
4. **Discovery:** Automated detection refreshes the `detected` fields, enabling drift comparison against `defined` intent.

The inventory snapshot timestamp is `2026-12-03T13:50:21Z`, indicating the last full discovery run.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node can be upgraded to 32 GB or 64 GB by populating ChannelA-DIMM1 and ChannelB-DIMM1. This would enable serving larger models or running additional services alongside `llama-server`. The planned `code-scout` role may drive such an expansion.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to this host |
| **VRAM** | Video RAM — memory on the GPU, used for model weights and inference buffers |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the memory standard used here |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **Drift** | Mismatch between defined (intended) state and detected (actual) state |
| **Tier-1-fast-tactician** | Role label for a low-latency, quick-response inference node |
| **Bare-metal inference** | Running AI models directly on hardware without containerization overhead |
| **Code-scout** | Planned future role for automated code review/scouting tasks |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system |
| **qwen2.5-coder-7b** | A 7-billion parameter language model fine-tuned for code generation |
| **llama-server** | A lightweight HTTP server for running GGUF-format language models |
| **GTX 1080

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:48 AM EST.*
