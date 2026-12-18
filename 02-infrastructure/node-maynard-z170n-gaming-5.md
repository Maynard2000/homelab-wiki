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

The service is defined once in the `services.defined` block and confirmed by discovery in `services.detected`. The unit name is templated from inventory, allowing the same playbook to deploy across heterogeneous nodes without hardcoding systemd unit paths.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no drift. The `future` role `code-scout` is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift** (`drift: none`). Both `defined` and `detected` status are `active`, and the loaded model on port 8080 (`qwen2.5-coder-7b`) matches the declared service configuration. This is the cleanest state a node can maintain.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, DIMM slot population, and part numbers—providing a hardware ground truth separate from the role/service definitions in `profile_infra.yaml`.

## Deployment & Wiring

### Endpoint Configuration

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values resolve from `inventory.json` at deploy time. The node is marked `registered: true`, meaning it is discoverable and reachable by the homelab orchestration layer.

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (state: `enabled`). The unit name is templated from inventory, so the actual `.service` file path is resolved at provisioning time. The service is configured to load `qwen2.5-coder-7b` at startup, confirmed by the `loaded_models` status field showing `:8080 -> qwen2.5-coder-7b`.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values in `profile_infra.yaml` resolve against this snapshot. Any changes to the node's IP, SSH port, or service configuration require updating `inventory.json` and re-running the relevant Ansible playbooks to propagate.

### Comparison with Homelab Peers

Unlike `agx-orin` (which shows drift—defined as active but detected as unreachable), `maynard-Z170N-Gaming-5` is fully operational with no connectivity or configuration gaps. It serves as a reliable reference node for the homelab's inference tier.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a node on the network (e.g., `maynard.local`). |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware at boot before the OS loads. |
| **DIMM** | Dual In-line Memory Module—a physical RAM stick that slots into the motherboard. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the standard RAM type for this platform. |
| **MT/s** | Mega Transfers per second—measures memory data rate. |
| **Drift** | The difference between *defined* intent (what the config says should be running) and *detected* reality (what discovery finds actually running). Zero drift means perfect alignment. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency inference—typically code completion or short-response tasks. |
| **Bare-metal inference** | Running model inference directly on hardware without containerization or virtualization overhead. |
| **Code-scout** | A planned future role for automated code review or code-quality scouting workflows. |
| **llama-server** | An HTTP server that hosts and serves GGUF-format language models via a REST API, typically using the llama.cpp backend. |
| **GGUF** | A binary file format for storing quantized language models, optimized for efficient CPU/GPU inference. |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-focused language model from the Qwen 2.5 family, fine-tuned for programming tasks. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Ansible playbook** | A YAML-defined automation script that configures and deploys services across nodes in an infrastructure-as-code workflow. |
| **inventory.json** | The central data file holding per-node facts (

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:40 AM EST.*
