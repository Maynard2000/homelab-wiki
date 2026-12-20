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

The service is defined with `state: enabled`, meaning it should start on boot via its systemd unit. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no role drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

Zero drift means the node's observed state matches operator intent exactly. This is the ideal state for a production homelab node.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103` via SSH on a port defined in inventory. Its FQDN is also templated from `inventory.json`. The `llama-server` API is exposed on port **8080**, following the same convention used across the homelab (e.g., `agx-orin` also serves llama-server on 8080).

### Systemd Unit

The service runs as a systemd unit (referenced via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The node's init system is templated from inventory but is systemd-based, consistent with the `state: enabled` declaration which maps to `systemctl enable`.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—DMI vendor info, BIOS version/date, full memory slot enumeration with manufacturer codes and part numbers. It serves as the ground-truth hardware reference, separate from the role/service definitions in `profile_infra.yaml`.

### Inventory Templating Pattern

All node-specific values use the `${INVENTORY.maynard-Z170N-Gaming-5.<key>}` pattern. This keeps `profile_infra.yaml` portable and avoids hardcoding IPs, ports, or paths. The inventory snapshot date is `2026-12-03T13:50:21Z`, meaning all templated values reflect that point-in-time capture.

### Comparison with Homelab Peers

| Node | Role | GPU | Drift |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | present |

The maynard node is the only compute node currently showing zero drift, making it the most reliable inference endpoint in the cluster.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix (e.g., `maynard.homelab.local`). |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware before the OS boots. |
| **DDR4** | Double Data Rate 4 SDRAM—the current-generation (pre-DDR5) memory standard. |
| **DIMM** | Dual In-line Memory Module—a physical RAM stick that slots into the motherboard. |
| **Drift** | The difference between *defined* (operator intent) and *detected* (observed reality) state. Zero drift = perfect alignment. |
| **FQDN** | Fully Qualified Domain Name—complete domain-resolvable hostname. |
| **IaC** | Infrastructure as Code—managing servers via declarative YAML/JSON rather than manual setup. |
| **LLM** | Large Language Model—AI model capable of text generation, completion, and reasoning. |
| **MT/s** | Mega Transfers per second—memory speed metric (roughly equivalent to MHz for DDR). |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access to a machine. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **Tier-1-fast-tactician** | Homelab role designation for a node optimized for fast, low-latency inference responses. |
| **Bare-metal inference** | Running AI models directly on hardware without containerization or virtualization overhead. |
| **Code-scout** | Planned future role for automated code review and scouting workflows. |
| **qwen2.5-coder-7b** | A 7-billion parameter code-specialized LLM from Alibaba's Qwen model family. |
| **GTX 1080 Ti** | NVIDIA's Pascal-architecture GPU (11 GB VRAM), capable of running

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:47 PM EST.*
