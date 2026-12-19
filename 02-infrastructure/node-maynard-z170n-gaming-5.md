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

The service is defined with `state: enabled`, meaning it starts on boot. Detection confirms it is currently **running** on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no role drift. The `code-scout` role is aspirational and excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the node's observed state matches the operator-authored intent exactly. This is the target state for all homelab nodes.

## Deployment & Wiring

### Network Endpoint

The node is reachable at `192.168.1.103` with SSH and FQDN resolved from `inventory.json`. The `llama-server` API is exposed on port **8080**, following the homelab convention for LLM inference endpoints (shared with `agx-orin`).

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, DIMM slot population, and memory speeds—providing a ground-truth reference for hardware audits and upgrade planning.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values (`${INVENTORY.*}`) resolve against this snapshot, ensuring reproducible configuration across deployments.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node can be upgraded to 64 GB by populating ChannelA-DIMM1 and ChannelB-DIMM1 with matching DDR4 modules. This would support larger models or additional concurrent workloads. The GTX 1080 Ti (11 GB VRAM) currently constrains model size to the 7B parameter range.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Bare-metal** | Software running directly on physical hardware without a hypervisor or VM layer. |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware at boot. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM; the current mainstream RAM standard. |
| **DIMM** | Dual In-line Memory Module—a physical RAM stick that slots into the motherboard. |
| **Drift** | Mismatch between defined (intended) state and detected (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name resolving to this host. |
| **GPU** | Graphics Processing Unit—a parallel processor used here for AI inference acceleration. |
| **IaC** | Infrastructure as Code—managing systems through declarative config files in version control. |
| **LLM** | Large Language Model—a neural network trained on text for generation/completion tasks. |
| **MT/s** | Mega Transfers per second—memory bandwidth speed metric. |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access. |
| **Systemd unit** | A service managed by systemd, Linux's init system (start/stop/enable). |
| **Tier-1-fast-tactician** | Homelab role label: a fast, low-latency inference node for quick tasks. |
| **VRAM** | Video RAM—memory on the GPU, critical for model size limits. |
| **x86_64** | 64-bit Intel/AMD processor architecture. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:47 PM EST.*
