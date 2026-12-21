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

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM, OS, init system, and Docker availability.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Definition

The node declares one service:

| Property | Value |
|----------|-------|
| Name | llama-server |
| Port | 8080 |
| Unit | Templated via inventory |
| State | enabled |
| Model | qwen2.5-coder-7b |

The detected state confirms `llama-server` is **running** on port 8080, serving `qwen2.5-coder-7b`. The `future` services array is empty—no additional services are planned for this node at this time.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts: vendor strings, BIOS version/date, full DIMM slot inventory with manufacturer IDs and part numbers. It serves as the ground truth for hardware discovery and capacity planning.

### Status & Drift

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Future | active |
| Drift | none |
| Loaded Models | :8080 → qwen2.5-coder-7b |

Zero drift means the node's observed state matches operator intent exactly. The inventory snapshot date is `2026-12-03T13:50:21Z`.

## Deployment & Wiring

### Network & Access

- **IP Address:** 192.168.1.103
- **SSH Port:** Templated via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN:** Templated via `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`
- **[LLM](/06-learning/how-rag-works) [API](/glossary#api) Port:** 8080 (llama-server)

### Service Management

The `llama-server` service is managed as a systemd unit (the unit name is templated via inventory). It is set to `enabled` state, meaning it starts on boot. The service exposes an OpenAI-compatible API on port 8080, serving the `qwen2.5-coder-7b` model for code-focused inference.

### IaC Integration

The node participates in the homelab's Infrastructure-as-Code pipeline:

1. **Inventory source:** `~/homelab-iac/inventory.json` provides all templated values.
2. **Profile declaration:** `profile_infra.yaml` defines roles, services, and expected state.
3. **Hardware record:** `homelab-iac/hardware/maynard-z170n-gaming-5.yaml` stores discovered hardware facts.
4. **[Drift](/glossary#drift) detection:** Automated discovery compares detected state against defined intent. Current drift is **none**.

### Comparison with Cluster Peers

Unlike `agx-orin` (which runs three services: qdrant, raphael-rag, and llama-server with a 35B parameter model), `maynard` is intentionally lean—single service, single model, focused purely on fast code completion. The GTX 1080 Ti's 11 GB VRAM comfortably fits the 7B parameter coder model with room for context.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical RAM stick form factor used in desktop/laptop motherboards. |
| **MT/s** | Mega Transfers per second—measures memory bandwidth speed. Higher = faster RAM. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM, the current (or recent) standard for desktop memory. |
| **VRAM** | Video RAM—memory on a GPU, used to hold model weights during inference. |
| **IaC** | Infrastructure as Code—managing servers via declarative config files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain (e.g., `maynard.homelab.local`). |
| **Drift** | The difference between what's *defined* (intent) and what's *detected* (reality). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | Homelab role name for a node optimized for speed over depth—quick responses, smaller models. |
| **Bare-metal inference** | Running AI models directly on hardware without containerization or virtualization overhead. |
| **Code-scout** | Planned future role for automated code review/scanning workflows. |
| **llama-server** | A lightweight HTTP server that serves GGUF-format language models with an OpenAI-compatible API. |
| **GGUF** | A model file format optimized for llama.cpp-based inference—quantized, portable, single-file. |
| **qwen2.5-coder-7b** | A 7-billion parameter language model from Alibaba's Qwen family, fine-tuned for code tasks. |
| **systemd unit** | A service definition file managed by systemd, Linux's init system. Controls start/stop/enable behavior. |
| **Schema version** | A version marker on config files ensuring tooling parses them correctly (currently `1.0

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:45 PM EST.*
