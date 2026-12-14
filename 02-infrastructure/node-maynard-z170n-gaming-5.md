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

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping `:8080 -> qwen2.5-coder-7b` is recorded in the status block.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment. The **code-scout** role is listed as future work and is excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

Zero drift indicates the node's observed state perfectly matches operator-defined intent. No reconciliation actions are required.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts: vendor strings, BIOS version/date, full DIMM slot inventory with manufacturer codes and part numbers, and memory speed negotiation details. It serves as the ground-truth hardware reference separate from the role/service declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`, keeping the profile declarative and environment-agnostic.

### Service Management

The `llama-server` service is managed as a systemd unit (the unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). It is set to `enabled`, ensuring automatic startup on boot. The service listens on port **8080** and serves the `qwen2.5-coder-7b` GGUF model.

### Inventory Snapshot

The current inventory snapshot timestamp is `2026-12-03T13:50:21Z`. All `${INVENTORY.*}` references resolve against this snapshot, providing a consistent point-in-time view of the node's configuration.

### Registration

The node is marked `registered: true` in `profile_infra.yaml`, confirming it is an active, managed member of the homelab fleet. It is discoverable and monitored by the infrastructure tooling.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node has headroom for memory upgrades. The current 16 GB configuration is sufficient for the 7B-parameter model but could support larger models if memory is expanded and the platform allows.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a host (e.g., `maynard.local`). |
| **GGUF** | A model file format used by llama.cpp for storing quantized language model weights. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like ML inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files. |
| **LLM** | Large Language Model — an AI model trained on text data to generate and complete language. |
| **MT/s** | Mega Transfers per second — a measure of memory bus speed. |
| **RAG** | Retrieval-Augmented Generation — a technique combining retrieval with generation for better accuracy. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency inference tasks. |
| **YAML** | Yet Another Markup Language — a human-readable data serialization format used in config files. |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a system. |
| **Bare-metal** | Software running directly on physical hardware without a hypervisor or VM layer. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:43 AM EST.*
