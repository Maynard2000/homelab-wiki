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

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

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

This node is the homelab's gold standard for configuration hygiene. Every defined attribute matches observed reality.

## Deployment & Wiring

### Network & Access

- **IP Address:** `192.168.1.103`
- **SSH Port:** templated via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN:** templated via `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`
- **LLM API:** port `8080` (HTTP, OpenAI-compatible endpoint via llama-server)

### Systemd Service

The `llama-server` service runs as a systemd unit (the exact unit name is templated from inventory). It is set to `enabled` state, ensuring automatic startup on reboot. The service binds to port 8080 and loads the `qwen2.5-coder-7b` GGUF model.

### IaC Integration

The node's hardware details are also captured in a dedicated hardware file at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`, which stores low-level system facts (DMI data, memory slot details, BIOS version). This file feeds discovery and inventory generation, which in turn populates the `${INVENTORY.*}` template variables used in `profile_infra.yaml`.

### GPU Considerations

The GTX 1080 Ti provides 11 GB of VRAM, sufficient for the 7B-parameter `qwen2.5-coder-7b` model at quantized precision. The 16 GB system RAM acts as overflow but the model should fit primarily in GPU memory for the low-latency inference this node is designed to deliver.

### Expansion Path

Two empty DIMM slots allow RAM expansion up to 64 GB. The `code-scout` future role may require additional model loading or tooling, but no additional services are currently defined in the `future` services list (it is empty).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.homelab.local`) |
| **GGUF** | A binary model file format used by llama.cpp for storing quantized language models |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference |
| **VRAM** | Video RAM — memory on the GPU, faster and more bandwidth-rich than system RAM for model weights |
| **DDR4** | Double Data Rate 4 SDRAM — the current-generation (pre-DDR5) standard for system memory |
| **MT/s** | Mega Transfers per second — measures memory speed; higher is faster |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick that plugs into the motherboard |
| **DMI** | Desktop Management Interface — standardized data about hardware (vendor, board, BIOS) exposed by the system |
| **Drift** | The difference between what you *declared* should be true (defined) and what is *actually* true (detected) |
| **Tier-1-fast-tactician** | A homelab role designation meaning this node handles quick, latency-sensitive inference tasks |
| **Bare-metal inference** | Running AI models directly on physical hardware (not in a VM or container) for maximum performance |
| **Code-scout** | A planned future role for automated code review or code-quality analysis workflows |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages startup, restarts, and logging |
| **llama-server** | The HTTP server component of llama.cpp that exposes an OpenAI-compatible API for running local LLMs |
| **Template variable** | A placeholder like `${INVENTORY.node.field}` resolved at runtime from a central inventory file |

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:37 PM EST.*
