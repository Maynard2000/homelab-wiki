# Compute Node: maynard-Z170N-Gaming-5

## Purpose & Architecture

`maynard-Z170N-Gaming-5` (`192.168.1.103`) is the homelab's **Tier-1 Fast Tactician** — a bare-metal inference node designed for low-latency, code-focused language model serving. It is built around a Skylake-era desktop CPU paired with a dedicated GPU for accelerated inference.

The primary mission of this node is to serve as a fast, responsive inference endpoint for coding tasks. It currently hosts the `qwen2.5-coder-7b` model, optimized for code generation and completion workloads. Its role classification — `tier-1-fast-tactician` — distinguishes it from the deeper, slower reasoning performed by Tier-2 nodes like `agx-orin`, which handle larger models (Qwen4-35B) for strategic analysis.

A future role, `code-scout`, is planned but not yet active. This would likely extend the node's capabilities into automated code review or scouting workflows.

### Hardware Platform

| Component | Detail |
|---|---|
| Motherboard | Gigabyte Z170N-Gaming 5 (Mini-ITX) |
| CPU | Intel Core i7-6700K @ 4.00 GHz |
| Architecture | x86_64 |
| GPU | NVIDIA GeForce GTX 1080 Ti |
| BIOS | F5 (2016-04-25) |

The Z170N-Gaming 5 is a Mini-ITX board, making this a space-efficient build. The i7-6700K is a 4-core/8-thread Skylake processor — not the most powerful CPU by modern standards, but more than adequate for inference workloads where the GPU does the heavy lifting. The GTX 1080 Ti, with 11 GB of GDDR5X VRAM, provides solid acceleration for 7B-parameter models.

### Memory Configuration

The board has 4 DIMM slots with a maximum capacity of 64 GB. Currently, two slots are populated:

| Slot | Size | Type | Speed |
|---|---|---|---|
| ChannelA-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelA-DIMM1 | Empty | — | — |
| ChannelB-DIMM2 | Empty | — | — |
| ChannelB-DIMM3 | Empty | — | — |

## Configuration & Components

### Software Configuration

The node runs a minimal Linux distribution optimized for inference tasks. Key components include:

- **Docker**: Containerizes the inference service.
- **LLaMA Server**: Hosts the `qwen2.5-coder-7b` model for code generation.
- **Systemd**: Manages services and ensures they start on boot.

### Services

| Service | Port | Unit | State |
|---|---|---|---|
| LLaMA Server | 8080 | llama-server.service | enabled |

## Deployment/Wiring

### Ports

- **8080**: LLaMA Server for code generation.

### Systemd

- **llama-server.service**: Manages the LLaMA Server service.

### Playbooks

- **deploy-maynard.yml**: Automates the deployment and configuration of the node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **CPU**: Central Processing Unit — the brain of the computer.
- **GPU**: Graphics Processing Unit — specialized for parallel processing tasks.
- **RAM**: Random Access Memory — temporary storage for data.
- **BIOS**: Basic Input/Output System — firmware that initializes hardware.
- **Docker**: Containerization platform that packages applications.
- **Systemd**: System and service manager for Linux.
- **LLaMA Server**: A server that hosts language models for inference tasks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 11:52 AM EST.*
