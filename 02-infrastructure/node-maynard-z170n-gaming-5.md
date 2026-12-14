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

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the node's observed state matches the operator-authored intent exactly. This is the ideal state for all homelab nodes.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, per-slot memory details—separate from the role/service definitions in `profile_infra.yaml`. This separation keeps hardware discovery data distinct from operational intent.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `inventory.json` → `.ip` |
| SSH port | `inventory.json` → `.ssh_port` |
| FQDN | `inventory.json` → `.fqdn` |

All endpoint values are templated, not hardcoded. This allows the same `profile_infra.yaml` to work across environments by swapping the inventory source.

### Service Wiring

The `llama-server` service listens on port **8080**. The systemd unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, meaning the exact unit file name is resolved at deploy time from inventory. The service is set to `enabled`, ensuring it persists across reboots.

### GPU Dependency

The node relies on the **NVIDIA GeForce GTX 1080 Ti** for model inference. The `qwen2.5-coder-7b` model fits within the 11 GB VRAM of the 1080 Ti, making this a well-matched pairing for a fast-tactician role. The 16 GB system RAM provides headroom for model loading and KV-cache operations.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values resolve against this snapshot. Any changes to the node's IP, SSH port, or service configuration require updating `inventory.json` and re-running discovery to maintain zero-drift status.

### Comparison with Homelab Peers

Unlike `agx-orin` (which runs multiple services—qdrant, raphael-rag, and llama-server—and currently shows drift with an unreachable status), `maynard-Z170N-Gaming-5` is a focused single-service node. This simplicity contributes to its clean drift-free state and makes it a reliable, low-maintenance inference endpoint.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a node on the network |
| **KV-cache** | Key-Value cache—a GPU memory structure that stores attention keys/values during LLM inference, scaling with context length |
| **LLM** | Large Language Model—a neural network trained on text data for generation and completion tasks |
| **MT/s** | Mega Transfers per second—memory speed rating; the i7-6700K platform caps DDR4 at 2133 MT/s despite modules rated higher |
| **RAG** | Retrieval-Augmented Generation—a technique combining LLM output with external knowledge retrieval |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access to the node |
| **VRAM** | Video RAM—dedicated memory on a GPU; the GTX 1080 Ti has 11 GB |
| **Drift** | Mismatch between defined (intended) state and detected (actual) state; zero drift means perfect alignment |
| **Tier-1-fast-tactician** | Homelab role designation for a node optimized for quick, low-latency inference responses |
| **Bare-metal inference** | Running model inference directly on hardware without containerization or virtualization overhead |
| **Code-scout** | Planned future role for automated code review or scouting workflows |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system, controlling how services start and stop |
| **Templated value** | A placeholder (e.g., `${INVENTORY.*}`) resolved at deploy time from a central inventory file rather than hardcoded |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:28 PM EST.*
