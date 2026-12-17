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

The service is defined with a templated unit name and port, resolved at runtime from the inventory. Detection confirms `llama-server` is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the state semantics in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

This node is fully converged. The operator's declared intent matches the machine-observed reality exactly.

## Deployment & Wiring

### Network & Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → `192.168.1.103` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM port | 8080 (detected) |

All endpoint values are templated from `inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Unit

The `llama-server` service is managed as a systemd unit (the node's init system is referenced via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit is set to `enabled`, meaning it starts on boot. The unit name itself is templated, allowing flexibility if the unit file is renamed or versioned.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—providing a hardware-level source of truth separate from the service-level `profile_infra.yaml`.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values resolve against this snapshot. Any changes to the node's IP, RAM, or service configuration require updating `inventory.json` and re-running the relevant playbooks to propagate.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum, this node can be upgraded to 64 GB by populating ChannelA-DIMM1 and ChannelB-DIMM1 with matching DDR4 modules. This would enable serving larger models or running multiple models concurrently. The GTX 1080 Ti (11 GB VRAM) is the primary constraint on model size for GPU-accelerated inference.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **BIOS** | Basic Input/Output System—firmware that initializes hardware at boot before the OS loads. |
| **DDR4** | Double Data Rate 4—current-generation SDRAM standard; offers higher bandwidth than DDR3. |
| **DIMM** | Dual In-line Memory Module—a physical RAM stick that slots into the motherboard. |
| **Drift** | The difference between *defined* intent (what the operator declared) and *detected* reality (what the machine actually reports). Zero drift = perfect convergence. |
| **FQDN** | Fully Qualified Domain Name—the complete domain address (e.g., `host.lan`) used to reach a machine on the network. |
| **GPU** | Graphics Processing Unit—a specialized processor optimized for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code—managing servers via declarative config files rather than manual setup. |
| **LLM** | Large Language Model—an AI model trained on text to generate, complete, and reason about language. |
| **MT/s** | Mega Transfers per second—the effective data rate of a memory module. |
| **Playbook** | An Ansible automation script that applies configuration changes to a target node. |
| **RAM** | Random Access Memory—volatile working memory the CPU uses to run processes. |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access to a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Tier-1-fast-tactician** | This homelab's role taxonomy for a node optimized for speed and low-latency responses rather than deep reasoning. |
| **Unit** | A systemd unit file—a configuration that tells systemd how to manage a specific service, mount, or timer. |
| **VRAM** | Video RAM—memory on a GPU; determines the maximum model size that fits entirely on the

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:54 PM EST.*
