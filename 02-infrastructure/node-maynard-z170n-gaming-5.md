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
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with a templated port and unit name in `profile_infra.yaml`, resolving at runtime from the inventory. The detected state confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |

This node is fully converged: operator intent matches machine-observed reality across all dimensions—status, roles, and services.

## Deployment & Wiring

### Network Endpoint

The node is reachable at `192.168.1.103` on a templated SSH port and FQDN, both resolved from `inventory.json`. The `llama-server` API listens on port **8080**, serving OpenAI-compatible endpoints for inference requests.

### Service Management

The `llama-server` runs as a systemd unit (state: `enabled`), meaning it starts automatically at boot. The unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the profile portable across environments.

### Infrastructure-as-Code Integration

The node's hardware details are captured in a dedicated file at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`, which records the full SMBIOS data including vendor, board name, BIOS version, and per-slot memory topology. This file feeds discovery and validation pipelines.

The `profile_infra.yaml` schema version is `1.0`, with an inventory snapshot dated `2026-12-03T13:50:21Z`. All templated values resolve against `~/homelab-iac/inventory.json` at playbook execution time.

### GPU Considerations

The GTX 1080 Ti (Pascal architecture, 11 GB VRAM) comfortably fits the `qwen2.5-coder-7b` model with full GPU offload. The 16 GB system RAM provides headroom for KV-cache and context windows. With two empty DIMM slots, upgrading to 32 GB is straightforward if larger models or longer contexts are needed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|-----------|
| **SMBIOS** | System Management BIOS—standardized data about hardware exposed to the OS |
| **KV-cache** | Key-Value cache in transformer models; stores attention states for faster generation |
| **VRAM** | Video RAM—memory on a GPU, used for model weights and activations |
| **DIMM** | Dual In-line Memory Module—a physical RAM stick |
| **MT/s** | Mega Transfers per second—memory speed rating |
| **Drift** | Mismatch between defined (intent) and detected (reality) state |
| **FQDN** | Fully Qualified Domain Name—complete hostname with domain suffix |
| **IaC** | Infrastructure as Code—managing systems via declarative config files |
| **Tier-1-fast-tactician** | Role label: low-latency, quick-response inference node |
| **Bare-metal inference** | Running model serving directly on hardware, no container/VM layer |
| **Code-scout** | Planned role: automated code review or scouting workflows |
| **Systemd unit** | A service definition managed by systemd (Linux init system) |
| **Schema version** | Version tag on the profile format, ensuring compatibility |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:34 PM EST.*
