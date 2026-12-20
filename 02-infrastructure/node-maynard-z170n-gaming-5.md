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
| Model loaded | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is recorded as `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

Roles follow a three-tier declaration model:

| Tier | Roles |
|------|-------|
| Defined (intent) | `tier-1-fast-tactician`, `bare-metal-inference` |
| Detected (reality) | `tier-1-fast-tactician`, `bare-metal-inference` |
| Future (planned) | `code-scout` |

Defined and detected roles match exactly—no drift. The `code-scout` role is excluded from drift calculations per the state semantics in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |

This node is fully aligned: operator intent matches machine-observed reality.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → `192.168.1.103` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`. The node is registered (`registered: true`), meaning discovery and monitoring are active.

### Systemd Service

The `llama-server` service runs as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the profile portable across environments. The service is set to `enabled` state, ensuring it starts automatically on boot.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—providing a hardware ground truth separate from the service-oriented `profile_infra.yaml`.

### Inventory Snapshot

The current inventory snapshot is dated `2026-12-03T13:50:21Z`. All templated values resolve against this snapshot stored in `~/homelab-iac/inventory.json`.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, this node has headroom to double its RAM (to 32 GB) by populating ChannelA-DIMM1 and ChannelB-DIMM1. This would enable serving larger quantized models if the `code-scout` role materializes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical RAM stick that plugs into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; the memory standard used here. |
| **MT/s** | Mega Transfers per second—measures how many data transfers a memory module can perform per second. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name (e.g., `host.lan`) identifying a machine on the network. |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware at boot before the OS loads. |
| **x86_64** | 64-bit instruction set architecture used by Intel and AMD desktop/server CPUs. |
| **Drift** | The difference between what the operator *defined* (intent) and what the machine *detected* (reality). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | A role designation meaning this node handles quick, latency-sensitive inference tasks—first responder for LLM requests. |
| **Bare-metal inference** | Running AI model inference directly on physical hardware (no VM or container abstraction layer). |
| **Code-scout** | A planned future role for automated code review or code-quality scouting workflows. |
| **llama-server** | The inference server binary (from the llama.cpp project) that hosts and serves GGUF-format language models via an API. |
| **GGUF** | A model file format optimized for efficient inference with llama.cpp-compatible runtimes. |
| **IaC** | Infrastructure as Code—managing server configuration through declarative, version-controlled files rather than manual setup. |
| **Systemd** | The init system and service manager for most modern Linux distributions; controls which services start at boot. |
| **Inventory snapshot** | A point-in-time capture of all node facts (IP, RAM, OS, etc.) stored in `inventory.json` for templating resolution. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:35 PM EST.*
