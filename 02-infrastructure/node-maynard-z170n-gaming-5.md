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

The service is defined with a templated port and unit name in `profile_infra.yaml`, while discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the homelab's state semantics.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |

This node is fully compliant with its declared intent. No reconciliation is needed.

## Deployment & Wiring

### Network & Access

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API port | 8080 |

All endpoint values are resolved at runtime from `inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Service

The `llama-server` service is managed as a systemd unit (the node's init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is templated in the profile, allowing flexibility across environments. The service is set to `enabled`, meaning it starts on boot without manual intervention.

### Hardware Detail File

A dedicated hardware profile exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, DIMM slot population, memory speeds—discovered from the machine itself. It serves as the ground truth for hardware inventory and feeds into the templated variables consumed by `profile_infra.yaml`.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All node data reflects this point-in-time capture.

### IaC Repository

All configuration lives in `~/homelab-iac`. The node's declaration spans two files:

- **`profile_infra.yaml`** — role definitions, service specs, drift tracking
- **`hardware/maynard-z170n-gaming-5.yaml`** — hardware discovery data

Changes to either file propagate through the templating system into the live infrastructure definition.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical stick of RAM inserted into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM — the current standard memory type for this platform. |
| **MT/s** | Mega Transfers per second — measures how many data transfers a memory module performs per second. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to this host on the network. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup. |
| **LLM** | Large Language Model — an AI model trained on text data to generate and complete language. |
| **RAG** | Retrieval-Augmented Generation — a technique combining a language model with a knowledge retrieval system. |
| **SSH** | Secure Shell — the protocol used for encrypted remote terminal access to the node. |
| **Systemd** | The init system and service manager for most modern Linux distributions; controls which services start at boot. |
| **Drift** | The difference between what is *defined* (intended state) and what is *detected* (actual state). Zero drift means perfect alignment. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency inference responses. |
| **Bare-metal inference** | Running AI model inference directly on physical hardware without containerization or virtualization overhead. |
| **Code-scout** | A planned future role for automated code review or code-quality scouting workflows. |
| **GGUF** | A file format for storing quantized language models, commonly used with llama.cpp-based servers. |
| **x86_64** | The 64-bit processor architecture standard for Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:30 AM EST.*
