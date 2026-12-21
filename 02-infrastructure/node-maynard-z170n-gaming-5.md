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

### Role Definitions

| Category | Roles |
|----------|-------|
| Defined (intent) | tier-1-fast-tactician, bare-metal-inference |
| Detected (reality) | tier-1-fast-tactician, bare-metal-inference |
| Future (planned) | code-scout |

Defined and detected roles match exactly—no drift. The `code-scout` role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Configuration

The node runs one defined service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | Templated via inventory | enabled |

The detected state confirms `llama-server` is **running** on port `8080`, serving model `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Status & Drift

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery process has confirmed all roles, services, and states align.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers, and configured speeds. It serves as the authoritative hardware reference separate from the role/service declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP Address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`. The node is reachable on the local network at `192.168.1.103`.

### Service Port

The `llama-server` service listens on port **8080**. This is the standard LLM inference port used across the homelab (the `agx-orin` node also serves `llama-server` on 8080). The port is templated in `profile_infra.yaml` via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}` and resolves to `8080` in practice.

### systemd Unit

The service unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`. Based on the homelab convention (visible in the `agx-orin` node's explicit `llama-server.service`), this resolves to `llama-server.service`. The unit is declared `enabled`, meaning it starts on boot.

### Model Loading

The node currently loads a single model:

- **qwen2.5-coder-7b** — a 7-billion parameter code-focused language model from the Qwen2.5 family, optimized for code generation and completion tasks.

This model choice aligns with the node's tier-1-fast-tactician role: a smaller model on dedicated hardware delivers fast, low-latency responses for coding workflows without the overhead of larger general-purpose models.

### Comparison with agx-orin

| Aspect | maynard-Z170N-Gaming-5 | agx-orin |
|--------|------------------------|----------|
| Role | tier-1-fast-tactician | tier-2-deep-strategist |
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B (GGUF) |
| GPU | GTX 1080 Ti | Orin (nvgpu) |
| Services | llama-server only | llama-server, qdrant, raphael-rag |

The maynard node is purpose-built for fast code inference, while the agx-orin handles deeper strategic reasoning and serves as an edge AI worker with vector database and [RAG](/06-learning/how-rag-works) capabilities.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All configuration for this node is managed through the `~/homelab-iac` repository using Ansible-style templating and JSON inventory resolution.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical RAM stick form factor used in desktop/server motherboards. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM — current mainstream memory standard. |
| **MT/s** | Mega Transfers per second — measures memory bandwidth speed (one transfer = one data bus cycle). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node on the network. |
| **GGUF** | A binary model file format used by llama.cpp for quantized language models. |
| **RAG** | Retrieval-Augmented Generation — a technique combining LLM output with retrieved documents for better accuracy. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected) in infrastructure-as-code. |
| **Tier-1-fast-t

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:40 PM EST.*
