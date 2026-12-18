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

The service is defined with a templated unit name and port, resolved at deploy time from the inventory. The detected state confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |

Zero drift means the node's observed runtime state matches the operator-authored intent exactly. No remediation is needed.

## Deployment & Wiring

### Endpoint Configuration

The node's network identity is resolved from `inventory.json`:

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → `192.168.1.103` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (state: `enabled`, meaning it starts on boot). The unit name itself is templated from inventory, allowing flexible naming across nodes. The service exposes an OpenAI-compatible API endpoint at `:8080` serving `qwen2.5-coder-7b`.

### Hardware Detail File

A dedicated hardware profile exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—providing a ground-truth reference for hardware audits and capacity planning.

### Registration

The node is marked `registered: true` in `profile_infra.yaml`, confirming it is an active, managed member of the homelab fleet. It is discoverable by the infrastructure tooling and included in drift-detection scans.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node can be upgraded to 32 GB or 64 GB by populating ChannelA-DIMM1 and ChannelB-DIMM1. This would enable serving larger models or running multiple models concurrently. The GTX 1080 Ti (11 GB VRAM) currently constrains model size to the 7B parameter range.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix (e.g., `maynard.homelab.local`) |
| **DIMM** | Dual In-line Memory Module—a standard RAM stick form factor |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the memory standard used on this board |
| **MT/s** | Mega Transfers per second—memory speed rating |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware at boot |
| **VRAM** | Video RAM—memory on the GPU, used for model weights during inference |
| **systemd** | The default init system and service manager on most Linux distributions |
| **drift** | The difference between defined (intended) state and detected (actual) state |
| **tier-1-fast-tactician** | Role label for a low-latency, quick-response inference node |
| **bare-metal-inference** | Running model inference directly on hardware without containerization |
| **code-scout** | Planned future role for automated code review/scouting tasks |
| **IaC** | Infrastructure as Code—managing systems through declarative config files |
| **RAG** | Retrieval-Augmented Generation—combining LLM output with retrieved context |
| **LLM** | Large Language Model—a neural network trained on text for generation tasks |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-focused language model from the Qwen 2.5 family |
| **GTX 1080 Ti** | NVIDIA's Pascal-architecture GPU with 11 GB VRAM, used here for acceleration |
| **x86_64** | 64-bit Intel/AMD processor architecture |

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:05 AM EST.*
