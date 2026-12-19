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

The service is defined as **enabled** in the infrastructure profile and detected as **running** on port 8080 with the `qwen2.5-coder-7b` model loaded. The loaded model is confirmed at `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the machine's observed state matches the operator-authored intent exactly. No reconciliation is needed.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers, and configured speeds. It serves as the ground-truth reference for physical inventory and is separate from the role/service definitions in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`. The node is reachable on the local network at `192.168.1.103`.

### Service Wiring

The `llama-server` service is wired as follows:

1. **Port binding:** The service listens on port **8080**. The port is templated in the profile (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}`) but resolves to `8080` in practice, confirmed by detection.
2. **Systemd unit:** The unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`. The service is declared `enabled`, meaning it starts on boot.
3. **Model loading:** The node loads `qwen2.5-coder-7b` at startup, serving it on the same port. The loaded model is tracked in `status.loaded_models`.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values in `profile_infra.yaml` resolve against this snapshot. Any changes to the node's IP, SSH port, or service configuration require updating `inventory.json` and re-running the relevant playbooks to propagate.

### IaC Repository

The infrastructure-as-code repository lives at `~/homelab-iac`. The node's configuration spans two files:

- **`profile_infra.yaml`** — roles, services, drift status, and templated endpoint references.
- **`hardware/maynard-z170n-gaming-5.yaml`** — physical hardware inventory (board, BIOS, DIMMs).

Both files are version-controlled and serve as the authoritative source for the node's declared state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files instead of manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.local`). |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick plugged into the motherboard. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the current standard RAM type for this platform. |
| **MT/s** | Mega Transfers per second — measures memory data rate; 2133 MT/s means 2133 million transfers/sec. |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware before the OS boots. |
| **Drift** | The gap between what the config says should be true (defined) and what the machine actually reports (detected). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | A homelab role designation meaning this node handles quick, latency-sensitive inference tasks. |
| **Bare-metal inference** | Running AI models directly on physical hardware rather than inside a VM or container. |
| **Code-scout** | A planned future role for automated code review or scouting workflows. |
| **llama-server** | A lightweight HTTP server that hosts and serves GGUF-format language models via an API. |
| **qwen2.5-coder-7b** | A 7-billion-parameter language model from the Qwen family, fine-tuned for code generation. |
| **GGUF** | A binary

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:23 PM EST.*
