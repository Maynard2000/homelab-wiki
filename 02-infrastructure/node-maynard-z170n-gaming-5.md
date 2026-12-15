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

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is currently **running** on port 8080 with the `qwen2.5-coder-7b` model loaded. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The **tier-1-fast-tactician** designation positions this node as the go-to for quick, latency-sensitive inference tasks. The **bare-metal-inference** role confirms it runs inference workloads directly on hardware without containerization overhead.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active

This clean state means the operator's declared intent in `profile_infra.yaml` matches what discovery has observed on the machine. No reconciliation is needed.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—providing a hardware-level source of truth separate from the role/service definitions in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| Inference Port | 8080 |

The node is reachable at `192.168.1.103` on the local network. The inference API is exposed on port **8080**, consistent with the `llama-server` convention used across the homelab (the `agx-orin` node also serves `llama-server` on 8080).

### Systemd Integration

The `llama-server` service is managed as a systemd unit. The unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the actual unit file name to be resolved from the inventory at deployment time. The service is set to `enabled`, ensuring it starts automatically on boot without manual intervention.

### Infrastructure-as-Code Pipeline

1. **Inventory source:** `~/homelab-iac/inventory.json` holds the raw facts (IP, RAM, OS, ports).
2. **Profile declaration:** `profile_infra.yaml` references inventory values via `${INVENTORY.*}` templates.
3. **Hardware detail:** `hardware/maynard-z170n-gaming-5.yaml` stores low-level hardware specs independently.
4. **Discovery:** Automated detection refreshes the `detected` fields, comparing them against `defined` to calculate drift.

The schema version is `1.0`, and the latest inventory snapshot is dated `2026-12-03T13:50:21Z`.

### Comparison with Homelab Peers

| Node | Role | GPU | Port |
|------|------|-----|------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | 8080 |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | 8080 |

The `maynard` node handles fast, tactical inference while `agx-orin` handles deeper strategic workloads. Both expose `llama-server` on port 8080 but serve different model classes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a specific host (e.g., `maynard.local`). |
| **GPU** | Graphics Processing Unit—a processor optimized for parallel math, used here for AI inference acceleration. |
| **IaC** | Infrastructure as Code—the practice of managing servers through declarative config files rather than manual setup. |
| **LLM** | Large Language Model—an AI model trained on text that can generate, complete, and reason about code and prose. |
| **MT/s** | Mega Transfers per second—a measure of memory speed; higher is faster. |
| **RAM** | Random Access Memory—volatile working memory; more RAM allows larger models to load. |
| **SSH** | Secure Shell—a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions; controls which services start at boot. |
| **TLA** | Three-Letter Acronym—an abbreviation formed from the initial letters of a phrase (e.g., RAM, GPU). |
| **YAML** | YAML Ain't Markup Language—a human-readable data format used for configuration files. |
| **Drift** |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:56 AM EST.*
