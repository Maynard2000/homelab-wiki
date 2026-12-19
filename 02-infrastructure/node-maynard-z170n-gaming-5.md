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
| Unit | `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Loaded model | `qwen2.5-coder-7b` |

The service is defined in `profile_infra.yaml` with its port and systemd unit name templated from the inventory file. The detected state confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly, contributing to the **zero drift** status. The `code-scout` role is listed under `future` and is excluded from drift calculations per the state semantics defined in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Future | active |
| Drift | none |

The node's status block confirms full alignment between operator intent and machine-observed reality. No remediation is required.

## Deployment & Wiring

### Network Endpoints

| Endpoint | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → `192.168.1.103` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API | port `8080` |

All endpoint values are resolved at runtime from `~/homelab-iac/inventory.json`. The node is registered (`registered: true`), meaning it is discoverable and reachable by the homelab orchestration layer.

### Systemd Service

The `llama-server` service is managed as a systemd unit. The unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` and is set to `enabled`, ensuring it starts on boot. The detected state confirms the service is currently `running`.

### Hardware Detail File

A dedicated hardware profile exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing the ground truth for hardware discovery and inventory reconciliation.

### IaC Repository Layout

| Path | Purpose |
|------|---------|
| `~/homelab-iac/profile_infra.yaml` | Node role, service, and drift definitions |
| `~/homelab-iac/inventory.json` | Runtime-resolved endpoint and hardware values |
| `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml` | Low-level hardware discovery data |

The inventory snapshot date is `2026-12-03T13:50:21Z`, establishing the point-in-time baseline for all templated values.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `maynard.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on text data to generate and complete language. |
| **MT/s** | Mega Transfers per second — a measure of memory bandwidth; higher values mean faster data access. |
| **RAG** | Retrieval-Augmented Generation — a technique combining LLM output with retrieved knowledge to improve accuracy. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages daemons and boot-time services. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for quick, low-latency inference responses. |
| **Bare-metal inference** | Running AI model inference directly on physical hardware without a hypervisor or container abstraction layer. |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a node; zero drift means perfect alignment. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick inserted into a motherboard slot. |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware during boot before the OS loads. |
| **x86_64** | A 64-bit CPU architecture standard used by Intel and AMD processors. |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel workloads like AI inference. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:45 AM EST.*
