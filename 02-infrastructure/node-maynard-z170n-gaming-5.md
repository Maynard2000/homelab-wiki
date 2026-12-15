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

Defined and detected roles match perfectly, contributing to the **zero drift** status. The `code-scout` role is listed under future and is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

This node is fully aligned—no configuration gaps or unexpected states.

## Deployment & Wiring

### Endpoint Configuration

The node's network identity is resolved through inventory templating:

- **IP Address:** `192.168.1.103`
- **SSH Port:** Templated via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN:** Templated via `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (referenced via the templated `unit` field in the service definition). The unit is set to `enabled`, meaning it starts automatically on boot. The init system is recorded in inventory under `${INVENTORY.maynard-Z170N-Gaming-5.init}`.

### Hardware Detail File

A dedicated hardware YAML file exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system data including vendor information, BIOS version, and full DIMM slot enumeration. It serves as the source of truth for hardware discovery and inventory population.

### GPU Acceleration

The node is equipped with an **NVIDIA GeForce GTX 1080 Ti**, providing CUDA-accelerated inference for the `qwen2.5-coder-7b` model. This GPU is the primary accelerator listed in the hardware specs and enables the low-latency response times expected from a tier-1-fast-tactician role.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, sourced from `~/homelab-iac/inventory.json`. All templated values resolve against this snapshot at deployment time.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `maynard.local`) |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and programming model for GPU-accelerated computing |
| **DDR4** | Double Data Rate 4 — a type of synchronous dynamic random-access memory (RAM) |
| **MT/s** | Mega Transfers per second — a measure of memory data transfer rate |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick that plugs into a motherboard slot |
| **BIOS** | Basic Input/Output System — firmware used to perform hardware initialization during boot |
| **systemd** | The default init system and service manager on most modern Linux distributions |
| **SSH** | Secure Shell — a protocol for secure remote login and command execution |
| **Drift** | The difference between defined (intended) configuration and detected (actual) state on a node |
| **Zero drift** | Perfect alignment between what is declared in IaC and what is observed running on the machine |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency inference responses |
| **Bare-metal inference** | Running AI model inference directly on physical hardware without containerization or virtualization |
| **Code-scout** | A planned future role for automated code review or code analysis workflows |
| **llama-server** | A lightweight HTTP server for running and serving large language models (part of the llama.cpp ecosystem) |
| **qwen2.5-coder-7b** | A 7-billion parameter language model from the Qwen family, fine-tuned for code generation and completion tasks |
| **Templated value** | A placeholder (e.g., `${INVENTORY.node.field}`) resolved at runtime from a central inventory source |
| **Inventory snapshot** | A point-in-time capture of all node configuration data used to resolve templates |

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:34 AM EST.*
