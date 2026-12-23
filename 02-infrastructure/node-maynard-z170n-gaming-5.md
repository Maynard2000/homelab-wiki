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

The board has 4 [DIMM](#learning-corner-acronyms-tlas--key-concepts) slots with a maximum capacity of 64 GB. Currently populated with 16 GB across two channels:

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

### Roles

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no drift. The future `code-scout` role is excluded from drift calculations per the homelab's state semantics.

### Service Definition

The node declares one service:

| Property | Value |
|----------|-------|
| Name | llama-server |
| Port | 8080 (templated via inventory) |
| Unit | Templated via inventory |
| State | enabled |
| Detected model | qwen2.5-coder-7b |

The detected state confirms `llama-server` is **running** on port 8080 with the `qwen2.5-coder-7b` model loaded. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, per-slot memory details—providing a ground-truth reference for hardware audits and upgrade planning.

## Deployment & Wiring

### Network & Access

| Item | Value |
|------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM API Port | 8080 |

All endpoint details are resolved at runtime from `inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Service

The `llama-server` service is declared with `state: enabled`, meaning it starts automatically on boot via its systemd unit. The unit name is templated through `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the actual unit file path to vary by environment without changing the profile.

### Drift Monitoring

The homelab tracks three states—**defined** (operator intent), **detected** (machine reality), and **future** (planned work). For this node:

- **Status drift**: `none` — defined and detected both report `active`
- **Role drift**: `none` — defined and detected roles are identical
- **Service drift**: `none` — `llama-server` is defined as enabled and detected as running

This zero-drift state means the node is operating exactly as declared. Any change to the running configuration that isn't reflected in `profile_infra.yaml` would surface as drift during the next discovery cycle.

### Playbook & IaC Context

The node lives in the `~/homelab-iac` repository. The `profile_infra.yaml` file uses a schema version of `1.0` with an inventory snapshot dated `2026-12-03T13:50:21Z`. Configuration management follows a declarative pattern: the profile describes desired state, and discovery tooling compares it against observed reality.

### Comparison with Cluster Peers

| Node | GPU | Model | Port |
|------|-----|-------|------|
| maynard-Z170N-Gaming-5 | GTX 1080 Ti | qwen2.5-coder-7b | 8080 |
| agx-orin | Orin (nvgpu) | Qwen4-35B-A3B | 8080 |

Both nodes expose `llama-server` on port 8080 but serve different models. The maynard node focuses on code-specific inference with a 7B parameter model, while the AGX Orin handles larger general-purpose workloads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical stick of RAM inserted into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM — the memory standard used on this board. |
| **MT/s** | Mega Transfers per second — measures how many times per second memory can read or write data. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to this node on the network. |
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup. |
| **LLM** | Large Language Model — the AI model class served by `llama-server` on this node. |
| **GPU** | Graphics Processing Unit — the GTX 1080 Ti accelerates model inference via CUDA. |
| **Drift** | The gap between declared intent (defined) and observed reality (detected); zero drift means perfect alignment. |
| **Systemd** | The init system and service manager on Linux; `enabled` means the service auto-starts at boot. |
| **Bare-metal** | Running directly on physical hardware without a hypervisor or virtualization layer. |
| **Tier-1-fast-tactician** | The homelab's role taxonomy label for a low-latency, fast-response inference node. |
| **Code-scout** | A planned future role for automated code review or scouting workflows. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:45 PM EST.*
