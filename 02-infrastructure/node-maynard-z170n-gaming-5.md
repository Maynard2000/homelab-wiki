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

The service is defined with a templated unit name and port, resolved at runtime from the inventory. Detection confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists.

### Drift Status

| Dimension | Defined | Detected | Drift |
|-----------|---------|----------|-------|
| Status | active | active | none |
| Roles | 2 defined | 2 detected | none |
| Services | 1 defined | 1 detected | none |

The node reports **zero drift** across all dimensions. This is the cleanest state a homelab node can achieve.

### Hardware Detail File

A dedicated hardware profile exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—discovered via hardware probing. It serves as the ground truth for physical-layer inventory and feeds into the templated variables consumed by `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API Port | 8080 |

All endpoint values are templated from `inventory.json`, keeping the infrastructure profile portable across environments.

### Systemd Integration

The `llama-server` service is managed as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit is set to **enabled**, meaning it starts automatically on boot. The unit name itself is resolved from inventory, allowing flexibility if the service is renamed or re-packaged.

### Model Serving

The node currently serves a single model:

- **qwen2.5-coder-7b** — a 7-billion parameter code-focused language model, served via `llama-server` on port 8080.

This model is optimized for code generation and completion, fitting the node's tier-1-fast-tactician role. The GTX 1080 Ti (11 GB VRAM) provides sufficient GPU memory for a 7B parameter model at standard quantization levels.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, captured from `~/homelab-iac/inventory.json`. All `${INVENTORY.*}` references resolve against this snapshot at playbook execution time.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node has headroom for memory upgrades. The planned **code-scout** role may require additional RAM or a secondary model, but no future services are currently defined (`future: []` in the services block).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot before the OS loads. |
| **DDR4** | Double Data Rate 4 — a generation of SDRAM memory standard; faster and more efficient than DDR3. |
| **DIMM** | Dual In-line Memory Module — the physical stick of RAM inserted into a motherboard slot. |
| **Drift** | The difference between *defined* intent (what you declared) and *detected* reality (what the machine actually reports). Zero drift = perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `maynard.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel workloads like neural network inference. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and complete language. |
| **MT/s** | Mega Transfers per second — the effective data rate of memory; higher means faster data access. |
| **RAM** | Random Access Memory — volatile working memory; more RAM allows larger models and more concurrent tasks. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages startup, shutdown, and service lifecycle. |
| **Tier-1-fast-tactician** | A homelab role designation meaning this node handles quick, latency-sensitive inference tasks — the "first responder" for model queries. |
| **VRAM

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:16 PM EST.*
