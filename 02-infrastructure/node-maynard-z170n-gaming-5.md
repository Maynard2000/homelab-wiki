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
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with a templated unit name and port, resolved at deploy time from the inventory. Detection confirms the service is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

This node is fully compliant: what the operator declared matches what the machine reports. No reconciliation is needed.

## Deployment & Wiring

### Network Endpoint

The node is reachable at `192.168.1.103` on the SSH port and FQDN defined in inventory. The `llama-server` API listens on port **8080**, exposing an OpenAI-compatible endpoint for inference requests.

### Service Management

The `llama-server` runs as a systemd unit (state: `enabled`), meaning it starts automatically at boot. The unit name is templated from inventory, keeping the profile portable across environments. The init system and OS are also inventory-driven, allowing the same `profile_infra.yaml` to describe heterogeneous nodes.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, DIMM slot population, and module part numbers—providing a hardware inventory independent of the service-layer profile.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values resolve against this snapshot, ensuring reproducible configuration state.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, this node can be upgraded to 64 GB by populating ChannelA-DIMM1 and ChannelB-DIMM1 with matching DDR4 modules. The GTX 1080 Ti (11 GB VRAM) comfortably hosts 7B-parameter models; larger models would require quantization or offloading.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical RAM stick that plugs into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; the current mainstream memory standard for this platform. |
| **MT/s** | Mega Transfers per second—measures how many data transfers a memory module completes per second (often used interchangeably with MHz for RAM). |
| **VRAM** | Video RAM—memory on a graphics card, used here to hold model weights for GPU-accelerated inference. |
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix (e.g., `maynard.homelab.local`). |
| **systemd** | The init system and service manager on modern Linux; handles starting, stopping, and enabling services at boot. |
| **drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift means the system matches its specification. |
| **tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node handling time-sensitive tasks. |
| **bare-metal-inference** | Running model inference directly on hardware without containerization or virtualization overhead. |
| **code-scout** | Planned future role for automated code review or code-quality scouting workflows. |
| **IaC** | Infrastructure as Code—managing server configuration through declarative, version-controlled files rather than manual setup. |
| **YAML** | Yet Another Markup Language—a human-readable data serialization format used throughout the homelab's configuration files. |
| **GPU** | Graphics Processing Unit—a parallel processor originally designed for rendering graphics, now widely used for accelerating machine learning workloads. |
| **BIOS** | Basic Input/Output System—the firmware that initializes hardware before the operating system boots. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:25 PM EST.*
