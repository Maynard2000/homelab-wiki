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
| State (defined) | enabled |
| State (detected) | running |
| Model loaded | `qwen2.5-coder-7b` |

The service is defined with `state: enabled` in the profile, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is recorded as `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no role drift exists. The `code-scout` role is future-planned and excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | **none** |

This node is fully converged. The operator's intent matches the machine-observed reality across all dimensions: registration, roles, services, and model loading.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103`. SSH port and FQDN are resolved from `inventory.json` via template variables. The node is marked `registered: true`, confirming it is an active participant in the homelab mesh.

### Service Wiring

The `llama-server` service listens on port **8080** and exposes an OpenAI-compatible API endpoint. Clients on the network can reach inference at:

```
http://192.168.1.103:8080
```

The systemd unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the unit file reference to be managed centrally in the inventory rather than hardcoded in the profile.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a hardware ground truth separate from the service-level profile.

### Comparison with agx-orin

Unlike the `agx-orin` node (which runs three services—qdrant, raphael-rag, and llama-server—and currently shows drift with an unreachable status), `maynard-Z170N-Gaming-5` is a lean single-service node. This simplicity contributes to its zero-drift state and makes it a reliable, predictable inference endpoint.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—a standard form factor for RAM sticks plugged into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; the memory technology used on this board. |
| **MT/s** | Mega Transfers per second—a measure of memory bandwidth speed. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name (e.g., `host.lan`) identifying a machine on a network. |
| **GPU** | Graphics Processing Unit—a processor optimized for parallel math, repurposed here for AI inference. |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware before the OS boots. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages how services start, stop, and restart. |
| **drift** | The gap between *defined* intent (what the operator declared) and *detected* reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **tier-1-fast-tactician** | A role designation meaning this node handles quick, latency-sensitive inference tasks—first responder for code generation. |
| **bare-metal-inference** | Running AI models directly on physical hardware (no VM or container abstraction) for maximum performance. |
| **code-scout** | A future role for automated code review or code-quality scouting workflows. |
| **IaC** | Infrastructure as Code—managing servers and services through declarative config files rather than manual setup. |
| **YAML** | Yet Another Markup Language—a human-readable data format used throughout the homelab for configuration. |
| **inventory.json** | The central source-of-truth file holding per-node facts (IP, RAM, OS) that profile templates reference via `${INVENTORY.*}` variables. |
| **qwen2.5-coder-7b** | A 7-billion-parameter language model from Alibaba's Qwen family, fine-tuned for code generation and completion. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:21 PM EST.*
