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

The board has 4 [DIMM](/glossary#dimm) slots with a maximum capacity of 64 GB. Currently populated with 16 GB across two channels:

| Slot | Size | Type | Speed |
|------|------|------|-------|
| ChannelA-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelA-DIMM1 | Empty | — | — |
| ChannelB-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelB-DIMM1 | Empty | — | — |

Modules are G.Skill F4-3200C16-8GTZ (rated for 3200 [MT/s](/glossary#mt-s) but running at 2133 MT/s due to platform limitations). Two slots remain available for future expansion.

## Configuration & Components

### Infrastructure Definition

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM, OS, init system, and Docker availability.

### Role Definitions

| Category | Roles |
|----------|-------|
| Defined (intent) | tier-1-fast-tactician, bare-metal-inference |
| Detected (reality) | tier-1-fast-tactician, bare-metal-inference |
| Future (planned) | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Configuration

The node runs one defined service:

| Property | Value |
|----------|-------|
| Name | llama-server |
| Port | 8080 |
| Unit | Templated via inventory |
| State (defined) | enabled |
| State (detected) | running |
| Model | qwen2.5-coder-7b |

The loaded model is confirmed at `:8080 -> qwen2.5-coder-7b`. The service is enabled at boot and actively serving inference requests.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts: vendor strings, BIOS version/date, full DIMM slot inventory with manufacturer codes and part numbers, and memory speed negotiation details. It serves as the ground-truth reference for hardware audits and capacity planning.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP Address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Service

The `llama-server` service is managed as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). It is set to `enabled` state, ensuring the inference endpoint starts automatically on boot. The detected state confirms it is actively running and responding on port 8080.

### Drift Monitoring

The node's status block tracks three dimensions:

| Dimension | State |
|-----------|-------|
| Defined | active |
| Detected | active |
| Drift | none |

Zero drift means the machine's observed behavior matches the operator's declared intent exactly. Any future divergence—such as a stopped service, changed port, or model swap—would be flagged by the discovery pipeline.

### IaC Repository Context

- **Repository**: `~/homelab-iac`
- **Inventory snapshot**: 2026-12-03T13:50:21Z
- **Schema version**: 1.0
- **State semantics**: `defined` = operator intent (authoritative); `detected` = machine-observed reality (read-only); `future` = planned work (excluded from drift)

### Expansion Path

With two empty DIMM slots and 64 GB max capacity, this node has headroom for additional RAM. The GTX 1080 Ti (11 GB VRAM) comfortably hosts the current 7B parameter model. The planned `code-scout` role may require additional model loading or companion services, but no future services are currently defined (`future: []` in the services block).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical stick of RAM that plugs into a motherboard slot. |
| **MT/s** | Mega Transfers per second—measures how many data transfers a memory module performs each second (often loosely called "MHz"). |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the current mainstream RAM standard for this platform. |
| **VRAM** | Video RAM—memory on a GPU, used to hold model weights during inference. |
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix (e.g., `maynard.homelab.local`). |
| **IaC** | Infrastructure as Code—managing servers via declarative config files rather than manual setup. |
| **Drift** | The gap between what you declared (intent) and what the machine is actually doing (reality). |
| **Tier-1-fast-tactician** | Homelab role label: a low-latency, quick-response inference node for time-sensitive tasks. |
| **Bare-metal inference** | Running AI model serving directly on hardware without containerization overhead. |
| **Code-scout** | Planned future role: automated code review or code-quality scouting workflows. |
| **llama-server** | The inference server binary (from llama.cpp) that loads GGUF models and exposes an OpenAI-compatible API. |
| **GGUF** | A model file format optimized for llama.cpp inference on CPU/GPU. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define how services start. |
| **Unit** | A systemd configuration file describing a service, mount, timer, or other system resource. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:58 AM EST.*
