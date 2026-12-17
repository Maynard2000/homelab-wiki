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
| Model | qwen2.5-coder-7b |

The service is defined with `state: enabled` in the infrastructure profile, meaning it starts automatically on boot. Detection confirms it is currently **running** on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active

This means the operator's declared intent matches the machine-observed reality exactly. The loaded model on `:8080` is `qwen2.5-coder-7b`, matching the detected service state.

## Deployment & Wiring

### Network & Endpoint

| Attribute | Value |
|-----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM Port | 8080 |

All endpoint values are resolved at runtime from `~/homelab-iac/inventory.json` via the `${INVENTORY.maynard-Z170N-Gaming-5.*}` template syntax. This keeps sensitive or environment-specific values out of the committed YAML.

### Systemd & Init

The node's init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}`. The `llama-server` service runs as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`) with `state: enabled`, ensuring it starts on boot without manual intervention.

### IaC Repository Structure

The node's configuration lives across two files in `~/homelab-iac`:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Role, service, and drift declarations |
| `hardware/maynard-z170n-gaming-5.yaml` | Hardware specs, memory slots, BIOS |

The hardware YAML captures low-level details (DIMM manufacturer codes, BIOS version, board vendor) for audit and capacity planning. The profile YAML is the authoritative source for role and service intent.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z** with schema version **1.0**. All template references resolve against this snapshot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `host.lan`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current standard RAM type |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot |
| **systemd** | The default init system and service manager on most Linux distributions |
| **drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **tier-1-fast-tactician** | Role label for a low-latency, quick-response inference node |
| **bare-metal-inference** | Running AI models directly on hardware without containerization |
| **code-scout** | Planned future role for automated code review/scouting tasks |
| **qwen2.5-coder-7b** | A 7-billion-parameter language model fine-tuned for code tasks by Alibaba's Qwen team |
| **llama-server** | A lightweight HTTP server for running GGUF-format language models locally |
| **GGUF** | The model file format used by llama.cpp and llama-server |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved context |
| **x86_64** | 64-bit processor architecture standard for Intel/AMD CPUs |

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:27 AM EST.*
