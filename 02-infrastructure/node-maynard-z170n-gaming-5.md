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

The service is defined with a templated unit name and port, resolved at deploy time from the inventory. The detected state confirms the service is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

This node is the homelab's gold standard for configuration fidelity. Every declared service is running, every role is detected, and no unplanned deviations exist.

### Hardware Detail File

A dedicated hardware YAML lives at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. It captures low-level system facts: vendor strings, BIOS version/date, full DIMM slot inventory with manufacturer codes and part numbers, and memory speed negotiation details. This file serves as the ground truth for hardware discovery and capacity planning.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| Address | `192.168.1.103` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API port | 8080 |

All endpoint values are resolved from `inventory.json` at provisioning time. The node is reachable on the local network and registered as `true` in the infrastructure profile.

### Systemd Service

The `llama-server` service is managed as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit is set to `enabled`, meaning it starts automatically on boot. The service binds to port 8080 and loads the `qwen2.5-coder-7b` GGUF model for inference.

### Inventory Integration

The node's configuration follows the homelab's templating pattern:

1. **`inventory.json`** holds the raw values (IP, SSH port, RAM, OS, Docker flag, service port/unit).
2. **`profile_infra.yaml`** references those values via `${INVENTORY.maynard-Z170N-Gaming-5.*}` placeholders.
3. **`hardware/maynard-z170n-gaming-5.yaml`** stores hardware-specific discovery data independent of the service layer.

This separation ensures hardware facts, service intent, and runtime detection are tracked in distinct files with clear ownership.

### GPU & Model Fit

The GTX 1080 Ti provides 11 GB of VRAM. The `qwen2.5-coder-7b` model fits comfortably within this budget, enabling full GPU offload for fast inference. This pairing is what makes the node viable as a **tier-1-fast-tactician**—low-latency responses for code completion without the overhead of distributed or CPU-bound inference.

### Expansion Path

With two empty DIMM slots and 64 GB max capacity, memory can be doubled to 32 GB by populating ChannelA-DIMM1 and ChannelB-DIMM1. This would support larger models or additional services. The planned **code-scout** role may require this headroom depending on model size requirements.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix (e.g., `maynard.homelab.local`). |
| **GGUF** | A model file format used by llama.cpp for storing quantized language model weights. |
| **GPU** | Graphics Processing Unit—a processor optimized for parallel math, used here for AI inference acceleration. |
| **IaC** | Infrastructure as Code—managing servers via declarative config files rather than manual setup. |
| **LLM** | Large Language Model—an AI model trained on text to generate and complete language. |
| **MT/s** | Mega Transfers per second—measures memory speed (how many data transfers happen per second). |
| **SSH** | Secure Shell—a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions; handles starting/stopping services. |
| **VRAM** | Video RAM—memory on a graphics card; determines how large a model can fit on the GPU. |
| **Drift** | The gap between what's declared (intent) and what's actually running (reality). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | A homel

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:21 AM EST.*
