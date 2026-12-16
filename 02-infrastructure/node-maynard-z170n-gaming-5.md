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

Defined and detected roles match perfectly—no drift. The `code-scout` role is planned but excluded from drift calculations per the state semantics in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches what discovery has observed on the machine. This is the ideal state for all homelab nodes.

## Deployment & Wiring

### Network & Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM port | 8080 |

All endpoint values are resolved at runtime from `~/homelab-iac/inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Unit

The `llama-server` service runs as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The node's init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}`, confirming systemd as the service manager. The unit is set to `enabled`, ensuring it starts automatically on boot.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a hardware inventory layer separate from the service/role declarations in `profile_infra.yaml`.

### Registration & Discovery

The node is marked `registered: true` in `profile_infra.yaml`, meaning it participates in automated discovery cycles. Discovery refreshes the `detected` fields (roles, services, status) without modifying the operator-authored `defined` fields. Drift is computed by comparing `defined` vs. `detected`.

### GPU & Accelerator

The NVIDIA GeForce GTX 1080 Ti provides GPU acceleration for inference. With 11 GB VRAM, it comfortably fits the `qwen2.5-coder-7b` model (approximately 4–5 GB at typical quantization levels), leaving headroom for context windows and KV cache.

### Expansion Path

Two empty DIMM slots allow memory upgrades up to the board's 64 GB maximum. The G.Skill modules are rated for 3200 MT/s but are clocked at 2133 MT/s—likely a BIOS or CPU memory controller limitation on the Z170 platform. Upgrading to larger DDR4 modules would increase available system RAM for model loading or multi-model serving.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix (e.g., `maynard.homelab.local`). |
| **KV Cache** | Key-Value cache—a GPU memory buffer that stores attention state during LLM inference, enabling faster token generation. |
| **LLM** | Large Language Model—an AI model trained on vast text data to generate and complete language. |
| **MT/s** | Mega Transfers per second—a measure of memory bandwidth speed. |
| **PCIe** | Peripheral Component Interconnect Express—the high-speed bus connecting GPUs and other expansion cards to the CPU. |
| **SSH** | Secure Shell—a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages how services start, stop, and restart. |
| **VRAM** | Video RAM—memory on a graphics card, used here for GPU-accelerated model inference. |
| **Zero Drift** | The state where declared intent (`defined`) matches observed reality (`detected`) with no discrepancies. |
| **YAML** | Yet Another Markup Language—a human-readable data format used throughout the homelab for configuration files. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:26 PM EST.*
