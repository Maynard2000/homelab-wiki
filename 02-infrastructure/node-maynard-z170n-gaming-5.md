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

The board has 4 [DIMM](#learning-corner-acronyms-tlas--key-concepts) slots with a maximum capacity of 64 GB. Currently populated with 16 GB across two channels:

| Slot | Size | Type | Speed |
|------|------|------|-------|
| ChannelA-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelA-DIMM1 | Empty | — | — |
| ChannelB-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelB-DIMM1 | Empty | — | — |

Modules are G.Skill F4-3200C16-8GTZ (rated for 3200 [MT/s](/glossary#mt-s) but running at 2133 MT/s due to platform limitations). Two slots remain available for future expansion.

## Configuration & Components

### Infrastructure Definition

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM size, OS, init system, and Docker availability.

### Roles

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no drift. The **code-scout** role is planned but excluded from drift calculations per the homelab's state semantics.

### Service Definition

The node runs one defined service:

| Property | Value |
|----------|-------|
| Name | llama-server |
| Port | 8080 (templated via inventory) |
| Unit | Templated via inventory |
| State | enabled |
| Detected model | qwen2.5-coder-7b |

The detected state confirms `llama-server` is **running** on port 8080, serving `qwen2.5-coder-7b`. The loaded models list shows `:8080 -> qwen2.5-coder-7b`, confirming the model is resident in GPU memory.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery pipeline has confirmed alignment across roles, services, and overall node status.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, per-slot memory details including manufacturer codes and part numbers. It serves as the ground truth for hardware discovery and feeds into the templated inventory references.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM API Port | 8080 |

All endpoint values are resolved at runtime from `~/homelab-iac/inventory.json` via the `${INVENTORY.maynard-Z170N-Gaming-5.*}` template syntax. This keeps the infrastructure profile declarative and environment-agnostic.

### Service Management

The `llama-server` service is declared with `state: enabled`, meaning it should start automatically on boot. The systemd unit name is templated via inventory, following the homelab convention of centralizing unit naming in the inventory file rather than hardcoding it in the profile.

### Comparison with agx-orin

For context, the homelab's other inference node `agx-orin` runs a larger model (`Qwen4-35B-A3B-UD-IQ4_XS`) on the same port 8080 but serves a different role (tier-2-deep-strategist). The `maynard` node specializes in code-focused inference with the smaller, faster `qwen2.5-coder-7b` model—appropriate for its tier-1-fast-tactician role where latency matters more than raw capability.

### Inventory Snapshot

The current inventory snapshot is dated `2026-12-03T13:50:21Z`. All node configurations reference this snapshot for resolution of templated values.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical RAM stick form factor used in desktop/laptop motherboards. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM—the current standard memory type for this platform. |
| **MT/s** | Mega Transfers per second—measures how many data transfers a memory module performs per second. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name (e.g., `host.lan`) identifying a node on the network. |
| **GPU** | Graphics Processing Unit—a processor optimized for parallel workloads, here used for AI inference acceleration. |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware at boot before the OS loads. |
| **Drift** | The difference between declared intent (defined state) and observed reality (detected state). Zero drift means perfect alignment. |
| **Tier-1-fast-tactician** | A homelab role designation for nodes optimized for fast, low-latency inference—prioritizing speed over model size. |
| **Bare-metal-inference** | Running AI models directly on physical hardware without containerization or virtualization overhead. |
| **Code-scout** | A planned future role for automated code review or code quality scouting workflows. |
| **llama-server** | The inference server binary (from llama.cpp) that serves GGUF-format language models via an API. |
| **GGUF** | A model file format optimized for efficient inference with llama.cpp-based runtimes. |
| **IaC** | Infrastructure as Code—the practice of declaring infrastructure in version-controlled files rather than manual configuration. |
| **Inventory** | The `inventory.json` file that stores per-node runtime values (IPs, ports, paths) referenced by templates in `profile_infra.yaml`. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:54 PM EST.*
