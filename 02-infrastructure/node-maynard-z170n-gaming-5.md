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

The board has 4 [DIMM](/glossary#dimm) slots with a maximum capacity of 64 GB. Currently populated with 16 GB across two channels:

| Slot | Size | Type | Speed |
|------|------|------|-------|
| ChannelA-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelA-DIMM1 | Empty | — | — |
| ChannelB-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelB-DIMM1 | Empty | — | — |

Modules are G.Skill F4-3200C16-8GTZ (rated for 3200 [MT/s](/glossary#mt-s) but running at 2133 MT/s due to platform limitations). Two slots remain available for future expansion.

## Configuration & Components

### Infrastructure Definition

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM, OS, init system, and Docker availability.

### Roles

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no role drift. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Definition

The node declares one service:

| Property | Value |
|----------|-------|
| Name | llama-server |
| Port | 8080 (templated via inventory) |
| Unit | Templated via inventory |
| State | enabled |
| Detected model | qwen2.5-coder-7b |

The detected state confirms `llama-server` is **running** on port 8080, serving `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, and DIMM part numbers—providing the ground truth for hardware discovery and inventory population.

### Drift Status

| Field | Defined | Detected | Drift |
|-------|---------|----------|-------|
| Status | active | active | none |
| Roles | 2 defined | 2 detected | none |
| Services | llama-server | llama-server | none |

Zero drift across all dimensions. The node is fully aligned with its declared intent.

## Deployment & Wiring

### Network & Access

| Property | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. SSH access and FQDN are managed through `inventory.json` templating, keeping sensitive or environment-specific values out of the profile definition.

### Systemd Service

The `llama-server` service is declared with `state: enabled`, meaning it starts on boot via systemd. The unit file name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`. The service exposes an OpenAI-compatible API on port 8080, serving the `qwen2.5-coder-7b` model for code-focused inference.

### Inventory Integration

All node-specific values flow from `~/homelab-iac/inventory.json` into `profile_infra.yaml` via variable substitution. The inventory snapshot date is **2026-12-03T13:50:21Z**. This separation means:

- **`inventory.json`** holds machine-specific facts (IP, RAM, OS, ports)
- **`profile_infra.yaml`** holds role definitions, service declarations, and drift tracking
- **`hardware/*.yaml`** holds low-level hardware discovery data

### Comparison with Homelab Peers

This node contrasts with `agx-orin`, which runs a larger model (`Qwen4-35B-A3B`) and hosts additional services (qdrant on 6333, raphael-rag on 8002). The maynard node is purpose-built for fast, lightweight code inference—a tier-1 role optimized for speed over depth.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical stick of RAM that plugs into a motherboard slot. |
| **MT/s** | Mega Transfers per second—measures how many data transfers a RAM module completes per second. Higher is faster. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the current standard for desktop memory. |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware before the OS boots. |
| **FQDN** | Fully Qualified Domain Name—the complete domain address of a machine (e.g., `maynard.homelab.local`). |
| **Drift** | The difference between what you *declared* a system should be (defined) and what it *actually is* (detected). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | A homelab role designation meaning this node handles quick, low-latency inference—first responder for code tasks. |
| **Bare-metal inference** | Running AI models directly on physical hardware without containerization or VM abstraction. |
| **Code-scout** | A planned future role for automated code review or code quality scouting (not yet active). |
| **llama-server** | A lightweight HTTP server that runs GGUF-format language models and exposes an OpenAI-compatible API. |
| **qwen2.5-coder-7b** | A 7-billion parameter language model from Alibaba's Qwen family, fine-tuned for code generation and completion. |
| **GGUF** | A binary model format optimized for CPU/GPU inference with the llama.cpp ecosystem. |
| **IaC** | Infrastructure as Code—managing server configuration through declarative files rather than manual setup. |
| **Systemd** | The init system and service manager on most modern Linux distributions; handles starting/stopping services. |
| **x86

---
*Curated by Raphael from Git + RAG on 2026-12-21 05:37 PM EST.*
