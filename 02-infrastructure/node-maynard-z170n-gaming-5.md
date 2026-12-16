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
| Model loaded | `qwen2.5-coder-7b` |

The service is defined as **enabled** (starts on boot) and detected as **running**, confirming alignment between declared intent and live state.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no drift. The `code-scout` role is planned but excluded from drift calculations per the state semantics in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active

This means the node's live configuration exactly matches the operator-authored intent. No remediation is required.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—providing a ground-truth reference for hardware audits and capacity planning.

## Deployment & Wiring

### Network Endpoint

| Attribute | Value |
|-----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. The `llama-server` exposes an OpenAI-compatible API on port 8080, allowing other homelab services (such as `raphael-rag` on `agx-orin`) to route inference requests here.

### Service Management

The `llama-server` runs as a systemd unit (state: enabled), ensuring it starts automatically on boot. The unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the profile DRY and environment-specific.

### Inventory Integration

All node-specific values flow from `~/homelab-iac/inventory.json` through template variables. This separation means:

1. **Hardware facts** live in `hardware/maynard-z170n-gaming-5.yaml`
2. **Service topology** lives in `profile_infra.yaml`
3. **Runtime values** (IP, ports, paths) live in `inventory.json`

This three-layer approach allows hardware swaps, IP changes, or service reconfigurations without editing the core infrastructure profile.

### Registration

The node is marked `registered: true`, meaning it is actively tracked by the homelab discovery and drift-detection pipeline. Discovery agents periodically verify that detected state matches defined state, flagging any divergence.

### Future Expansion Path

The `code-scout` role is listed under `future` roles. When activated, this will likely involve additional services or model configurations on this node. The two empty DIMM slots and the existing GTX 1080 Ti (11 GB VRAM) provide headroom for larger models or additional concurrent workloads.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical RAM stick that plugs into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; the memory standard used on this board. |
| **MT/s** | Mega Transfers per second—measures how many data transfers a memory module performs each second (often loosely called "MHz"). |
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix (e.g., `maynard.homelab.local`). |
| **VRAM** | Video RAM—memory on a GPU, used to hold model weights during inference. |
| **Drift** | The difference between what the operator *defined* (intent) and what the machine *actually reports* (reality). Zero drift = perfect alignment. |
| **Systemd** | The init system and service manager on most modern Linux distributions; handles starting, stopping, and monitoring services. |
| **Bare-metal** | Running directly on physical hardware without a hypervisor or container layer underneath. |
| **Tier-1-fast-tactician** | Homelab role designation for a node optimized for quick, low-latency inference responses. |
| **Code-scout** | Planned future role for automated code review or code-quality scouting workflows. |
| **IaC** | Infrastructure as Code—managing servers and services through declarative config files rather than manual setup. |
| **Inventory** | A JSON file (`inventory.json`) holding runtime-specific values (IPs, ports, paths) that get injected into templates. |
| **LLM** | Large Language Model—a neural network trained on text that can generate, complete, and reason about language. |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-focused LLM from Alibaba's Qwen family, optimized for programming tasks. |
| **GTX 1080 Ti** | NVIDIA's Pascal-architecture consumer GPU with 11 GB GDDR5X VRAM, used here for GPU-accelerated inference. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:11 AM EST.*
