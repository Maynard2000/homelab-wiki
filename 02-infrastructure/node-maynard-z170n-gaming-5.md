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

The service is defined with a templated unit name and port, resolved at runtime from the inventory. Detection confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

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
| Future status | active |
| Drift | **none** |

Zero drift indicates the node's observed state matches operator intent exactly. No remediation is required.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM port | 8080 |

All endpoint values are resolved from `~/homelab-iac/inventory.json` at playbook execution time. The node is registered (`registered: true`), meaning discovery and configuration management tooling will target it.

### Systemd Service

The `llama-server` service runs as a systemd unit (the node's init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit is set to `enabled`, ensuring it starts on boot. The service serves the `qwen2.5-coder-7b` GGUF model on port 8080, accessible to other homelab nodes for inference requests.

### Hardware Detail File

A dedicated hardware profile exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a hardware ground truth separate from the role/service definitions in `profile_infra.yaml`.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values reflect this snapshot. Any changes to the node's IP, SSH port, or service configuration require updating `inventory.json` and re-running the relevant Ansible playbooks to propagate.

### Expansion Notes

- **RAM**: Two empty DIMM slots (ChannelA-DIMM1, ChannelB-DIMM1) allow up to 64 GB total. Adding matched pairs would improve dual-channel throughput and enable larger models.
- **Future role**: The `code-scout` designation implies potential additional services or model deployments on this node, which would require new service entries in `profile_infra.yaml` and corresponding systemd units.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a node on the network (e.g., `maynard.local`). |
| **GGUF** | A binary model file format used by llama.cpp for storing quantized language model weights. |
| **GPU** | Graphics Processing Unit—a processor optimized for parallel math, used here for accelerating model inference. |
| **IaC** | Infrastructure as Code—the practice of managing servers via declarative config files rather than manual setup. |
| **LLM** | Large Language Model—an AI model trained on text data to generate and complete language. |
| **MT/s** | Mega Transfers per second—a measure of memory bandwidth speed. |
| **RAG** | Retrieval-Augmented Generation—an architecture combining a knowledge base with an LLM for grounded answers. |
| **SSH** | Secure Shell—a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define how services start. |
| **Unit** | A systemd configuration file describing a service, mount, timer, or other system resource. |
| **x86_64** | The 64-bit CPU architecture family used by Intel and AMD desktop/server processors. |
| **Drift** | The difference between defined (intended) state and detected (actual) state on a node. Zero drift means perfect alignment. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency inference responses. |
| **Bare-metal inference** | Running model inference directly on hardware without containerization or virtualization overhead. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:21 AM EST.*
