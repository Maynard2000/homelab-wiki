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

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the node's observed state perfectly matches operator-defined intent. This is the ideal state for all homelab nodes.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at deploy time from `inventory.json`, keeping the profile declarative and environment-agnostic.

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (the unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The service is set to `enabled`, ensuring it launches automatically at boot via the system's init manager.

The node runs bare-metal inference—no containerization layer is involved in serving the model. Docker status is tracked in inventory but the inference workload itself runs directly on the host.

### Hardware Detail File

A dedicated hardware YAML file exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts: vendor strings, BIOS version, memory slot population, DIMM part numbers, and speeds. It serves as the ground truth for hardware discovery and is separate from the role/service declarations in `profile_infra.yaml`.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, using schema version **1.0**. All node definitions in `profile_infra.yaml` reference this single snapshot for consistency.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Drift** | The difference between what the operator *defined* (intent) and what the machine *actually* reports (reality). Zero drift = perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor used here for accelerating LLM inference. |
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup. |
| **Init** | The initialization system that boots the OS and manages services (e.g., systemd). |
| **LLM** | Large Language Model — an AI model capable of generating and completing text/code. |
| **MT/s** | Mega Transfers per second — memory speed metric. Higher = faster data throughput. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM pulls in external knowledge before answering. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for speed and quick responses, as opposed to deeper/slower reasoning. |
| **YAML** | Yet Another Markup Language — a human-readable config file format using indentation. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:07 AM EST.*
