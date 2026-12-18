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
| Unit file | `${INVENTORY...services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Model loaded | `qwen2.5-coder-7b` |

The service is defined with a templated port and unit reference in the infrastructure profile, while discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded. The `loaded_models` status field records the binding as `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is listed under future and is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the machine's observed state matches the operator-authored intent exactly. No reconciliation is needed.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers, and configured speeds—providing the ground truth for hardware discovery and inventory validation.

## Deployment & Wiring

### Network Endpoint

| Attribute | Value |
|-----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`, keeping the infrastructure profile portable across environments.

### Service Management

The `llama-server` service runs as a systemd unit (state: enabled, meaning it starts on boot). The unit file name is templated via inventory, allowing flexibility if the unit name changes. The service listens on port **8080** and serves the `qwen2.5-coder-7b` GGUF model.

### Inventory Source

The canonical inventory lives at `~/homelab-iac/inventory.json` within the `homelab-iac` repository. The infrastructure profile references this file via the `inventory_source` field. A snapshot timestamp (`2026-12-03T13:50:21Z`) records when the current inventory state was captured.

### Registration

The node is marked `registered: true`, confirming it is an active, managed member of the homelab fleet. This flag gates whether the node participates in automated discovery, drift detection, and orchestration workflows.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node has headroom to double its RAM (from 16 GB to 32 GB) by populating ChannelA-DIMM1 and ChannelB-DIMM1. This would enable serving larger models or running additional inference workloads alongside `qwen2.5-coder-7b`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `maynard.local`). |
| **GGUF** | A binary file format used by llama.cpp for storing quantized language models. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference acceleration. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and complete language. |
| **MT/s** | Mega Transfers per second — a measure of memory bandwidth speed; higher values mean faster data access. |
| **RAG** | Retrieval-Augmented Generation — a technique that enhances LLM responses by fetching relevant external documents before generating an answer. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **systemd** | The init system and service manager used by most modern Linux distributions; manages how services start, stop, and restart. |
| **YAML** | Yet Another Markup Language — a human-readable data serialization format commonly used for configuration files. |
| **Drift** | The difference between what is *defined* (intended state) and what is *detected* (actual state) on a node. Zero drift means perfect alignment. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency inference—typically smaller models served quickly. |
| **Bare-metal inference** | Running AI model inference directly on physical hardware without containerization or virtualization overhead. |
| **Code-scout** | A planned future role for automated code review or code-quality scouting workflows. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:57 PM EST.*
