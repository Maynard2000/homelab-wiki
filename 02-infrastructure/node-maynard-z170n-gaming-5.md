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

The service is defined as `enabled` in the infrastructure profile and detected as `running` on the live system. The loaded model on port 8080 is confirmed as `qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the state semantics in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the operator's declared intent matches the machine-observed reality exactly.

## Deployment & Wiring

### Network & Endpoint

| Attribute | Value |
|-----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM Port | 8080 |

All endpoint values are resolved at runtime from `~/homelab-iac/inventory.json` via the `${INVENTORY.maynard-Z170N-Gaming-5.*}` template syntax. This keeps sensitive or environment-specific values out of the committed YAML.

### Service Management

The `llama-server` service runs as a systemd unit (the init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing flexibility across environments without modifying the infrastructure profile.

The service is configured to be `enabled` at boot, ensuring the inference endpoint is available after any reboot without manual intervention.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—DMI vendor info, BIOS version/date, full DIMM slot inventory with manufacturer codes and part numbers. It serves as the ground-truth hardware reference separate from the role/service declarations in `profile_infra.yaml`.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, meaning all templated values reflect the state of `inventory.json` at that point in time.

### Docker Status

Docker availability on this node is templated via `${INVENTORY.maynard-Z170N-Gaming-5.docker}`. The node's role as `bare-metal-inference` suggests it runs workloads directly on hardware rather than in containers, but the actual Docker state is resolved from inventory at deployment time.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a node on the network |
| **YAML** | Yet Another Markup Language—a human-readable data serialization format used for configuration |
| **DIMM** | Dual In-line Memory Module—a standard individual memory board/populated in a slot |
| **DDR4** | Double Data Rate 4 SDRAM—the generation of RAM technology used on this board |
| **MT/s** | Mega Transfers per second—measures memory data rate |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware at boot |
| **DMI** | Desktop Management Interface—standard for reporting hardware identity info |
| **GPU** | Graphics Processing Unit—specialized processor used here for AI inference acceleration |
| **x86_64** | 64-bit instruction set architecture used by Intel/AMD desktop CPUs |
| **Drift** | Discrepancy between declared intent (defined) and observed reality (detected) |
| **State semantics** | The framework distinguishing `defined` (operator intent), `detected` (observed), and `future` (planned) states |
| **Templating** | Using `${VARIABLE}` placeholders resolved at runtime from an external source |
| **systemd** | The init system and service manager on modern Linux distributions |
| **IaC** | Infrastructure as Code—managing infrastructure through declarative, version-controlled files |
| **tier-1-fast-tactician** | Role designation for a low-latency, quick-response inference node |
| **bare-metal-inference** | Running AI models directly on hardware without containerization |
| **code-scout** | Planned future role for automated code review/scouting workflows |
| **llama-server** | The inference server binary serving language models (from the llama.cpp project) |
| **qwen2.5-coder-7b** | A 7-billion parameter code-focused language model from the Qwen family |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:13 PM EST.*
