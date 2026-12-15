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

The service is defined once in `profile_infra.yaml` with templated port and unit references. The detected state confirms it is **running** on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the operator's declared intent matches the machine-observed reality exactly. The loaded model on port 8080 (`qwen2.5-coder-7b`) matches the detected service definition.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a hardware ground truth separate from the service-level declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM Port | 8080 |

All endpoint values are resolved at runtime from `~/homelab-iac/inventory.json` via the `${INVENTORY.maynard-Z170N-Gaming-5.*}` template syntax. This keeps sensitive or environment-specific values out of the profile YAML itself.

### Service Management

The `llama-server` service is managed as a **systemd unit** (the node's init system is templated via inventory but the unit-based state management is consistent with the homelab's pattern). The service is declared with `state: enabled`, meaning it starts on boot. The detected state confirms it is currently **running**.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, captured from the `~/homelab-iac` repository. All node declarations reference this snapshot for consistency.

### Registration

The node is marked `registered: true`, meaning it is actively tracked in the homelab inventory and subject to discovery-based drift detection. This distinguishes it from unregistered nodes (like `agx-orin`, which is `registered: false` and currently unreachable).

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node has headroom to increase RAM from 16 GB to 64 GB. This would enable serving larger models or running additional inference workloads alongside `qwen2.5-coder-7b`. The GTX 1080 Ti provides GPU acceleration for current model serving.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a node on the network. |
| **DIMM** | Dual In-line Memory Module—a standard RAM stick form factor used in desktop/server motherboards. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM—the memory standard used on this board. |
| **MT/s** | Mega Transfers per second—measures memory data transfer rate. |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware at boot. |
| **GPU** | Graphics Processing Unit—a processor optimized for parallel workloads like AI inference. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means perfect alignment. |
| **Tier-1-fast-tactician** | A role designation for a node that provides fast, low-latency inference—first responder for quick tasks. |
| **Bare-metal inference** | Running AI models directly on physical hardware without containerization or virtualization overhead. |
| **Code-scout** | A planned future role for automated code review or scouting workflows. |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system, controlling how services start, stop, and restart. |
| **IaC** | Infrastructure as Code—managing infrastructure through declarative configuration files rather than manual setup. |
| **LLM** | Large Language Model—an AI model trained on text data for generation and completion tasks. |
| **x86_64** | The 64-bit processor architecture used by Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:37 AM EST.*
