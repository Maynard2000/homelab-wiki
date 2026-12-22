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

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM, OS, init system, and Docker availability.

The hardware-specific data lives in `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`, which captures the full system inventory—board vendor, BIOS version, memory slot details, and part numbers—collected via automated discovery.

### Role Definitions

| Category | Roles |
|----------|-------|
| Defined (intent) | tier-1-fast-tactician, bare-metal-inference |
| Detected (reality) | tier-1-fast-tactician, bare-metal-inference |
| Future (planned) | code-scout |

Defined and detected roles match exactly, confirming no configuration drift. The `code-scout` role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Definition

The node runs one declared service:

| Property | Value |
|----------|-------|
| Name | llama-server |
| Port | 8080 |
| Unit | `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Model | qwen2.5-coder-7b |

The detected model string `qwen2.5-coder-7b` is confirmed in the `loaded_models` status field as `:8080 -> qwen2.5-coder-7b`, meaning the model is actively bound to port 8080 and serving inference requests.

### Status & Drift

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Future | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches what discovery tooling observes on the machine. No reconciliation is needed.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP Address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM Port | 8080 (detected) |

All endpoint values are resolved at runtime from `inventory.json` in the `~/homelab-iac` repository. The inventory snapshot date is **2026-12-03T13:50:21Z**.

### Systemd Service

The `llama-server` service is managed as a systemd unit (the node's init system is referenced via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name is templated from inventory, following the homelab convention of `<service>.service`. The service is set to `enabled`, meaning it starts automatically on boot.

### IaC Repository Structure

```
~/homelab-iac/
├── inventory.json                          # Runtime values (IP, ports, RAM)
├── profile_infra.yaml                     # Node declarations & roles
└── hardware/
    └── maynard-z170n-gaming-5.yaml        # Hardware discovery data
```

The separation keeps hardware facts (auto-discovered) distinct from operator intent (hand-authored in `profile_infra.yaml`). The `schema_version: '1.0'` header governs the structure.

### Comparison with Homelab Peers

| Node | Role | GPU | Model |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | qwen2.5-coder-7b |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | Qwen4-35B-A3B |

The tier-1 node prioritizes speed with a smaller 7B-parameter model on a dedicated GPU, while the tier-2 node on `agx-orin` handles deeper reasoning with a larger model.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—a physical RAM stick that plugs into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the current standard for desktop memory before DDR5. |
| **MT/s** | Mega Transfers per second—measures how many data transfers a memory module completes per second. |
| **FQDN** | Fully Qualified Domain Name—the complete domain address of a host (e.g., `maynard.local`). |
| **IaC** | Infrastructure as Code—managing servers via declarative config files instead of manual setup. |
| **LLM** | Large Language Model—an AI model trained on text to generate and complete language. |
| **RAM** | Random Access Memory—volatile working memory the CPU uses during operation. |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access to a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions; controls what starts at boot. |
| **Drift** | The gap between declared intent (what you wrote in config) and detected reality (what's actually running). Zero drift = perfect alignment. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:36 AM EST.*
