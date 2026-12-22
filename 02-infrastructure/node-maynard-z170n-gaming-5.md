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

The board has 4 [DIMM](#learning-corner-acronyms-tlas--key-concepts) slots with a maximum capacity of 64 GB. Currently populated with 16 GB across two channels:

| Slot | Size | Type | Speed |
|------|------|------|-------|
| ChannelA-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelA-DIMM1 | Empty | — | — |
| ChannelB-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelB-DIMM1 | Empty | — | — |

Modules are G.Skill F4-3200C16-8GTZ (rated for 3200 [MT/s](/glossary#mt-s) but running at 2133 MT/s due to platform limitations). Two slots remain available for future expansion.

## Configuration & Components

### Infrastructure Definition

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM size, OS, init system, and Docker availability.

### Role Definitions

The node carries three role tiers:

| Category | Roles |
|----------|-------|
| Defined (intent) | `tier-1-fast-tactician`, `bare-metal-inference` |
| Detected (reality) | `tier-1-fast-tactician`, `bare-metal-inference` |
| Future (planned) | `code-scout` |

Defined and detected roles match exactly—no drift. The `code-scout` role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Declaration

The node runs one defined service:

| Property | Value |
|----------|-------|
| Name | `llama-server` |
| Port | `8080` (templated via inventory) |
| Unit | Templated via inventory |
| State | `enabled` |
| Detected model | `qwen2.5-coder-7b` |

The detected state confirms `llama-server` is **running** on port 8080, serving `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Hardware Detail File

A dedicated hardware YAML lives at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers, and configured speeds—providing the ground truth for hardware discovery and validation.

## Deployment & Wiring

### Endpoint Configuration

| Property | Source |
|----------|--------|
| IP Address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values resolve from `~/homelab-iac/inventory.json`, keeping the profile declarative and environment-agnostic.

### Service Management

The `llama-server` service is declared with `state: enabled`, meaning it should start on boot. The systemd unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the unit file path to vary by environment without editing the profile.

### Drift Monitoring

The node's status block tracks three dimensions:

| Dimension | Value |
|-----------|-------|
| Defined | `active` |
| Detected | `active` |
| Drift | `none` |

Zero drift means the operator's intent in `profile_infra.yaml` matches what discovery has observed on the machine. Any divergence—such as a stopped service, changed port, or missing model—would surface here.

### Network Topology

The node listens on port **8080** for LLM inference requests. It is a bare-metal deployment (no containerization layer declared for the inference service), running directly on the host OS. The GTX 1080 Ti provides GPU acceleration for the `qwen2.5-coder-7b` model, making this node the fast-path for code-oriented completions in the homelab's multi-tier inference architecture.

### Comparison with Cluster Peers

Unlike `agx-orin` which runs three services (qdrant, raphael-rag, llama-server) with a larger 35B-parameter model, `maynard` is purpose-built for speed over depth. It trades model size for lower latency, fitting the tier-1-fast-tactician role in the cluster's routing hierarchy.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—a standard form factor for RAM sticks plugged into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; the memory type used on this board. |
| **MT/s** | Mega Transfers per second—a measure of memory bandwidth speed. Higher is faster. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name resolving to this host on the network. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift means perfect alignment. |
| **Tier-1-fast-tactician** | A role designation meaning this node handles quick, latency-sensitive inference requests—first responder in the model routing hierarchy. |
| **Bare-metal inference** | Running AI model serving directly on hardware without a container or VM abstraction layer. |
| **Code-scout** | A planned future role for automated code review or code-quality scouting workflows. |
| **llama-server** | The inference server binary (from llama.cpp) that loads and serves GGUF-format language models via an HTTP API. |
| **GGUF** | A model file format optimized for llama.cpp inference—quantized, self-contained, and efficient on CPU/GPU. |
| **IaC** | Infrastructure as Code—declaring system configuration in version-controlled files rather than manual setup. |
| **Inventory** | A JSON file (`inventory.json`) holding environment-specific values (IPs, ports, paths) that templated profiles reference. |
| **x86_64** | The 64-bit instruction set architecture used by Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:34 PM EST.*
