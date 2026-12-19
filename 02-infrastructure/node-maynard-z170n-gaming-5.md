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
| Unit file | `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Loaded model | `qwen2.5-coder-7b` |

The service is defined as a systemd unit (templated via inventory) and is set to `enabled`, meaning it starts on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly, contributing to the **zero drift** status. The `code-scout` role is future-only and excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Future | active |
| Drift | none |

The node is fully converged—no configuration gaps between intent and reality.

## Deployment & Wiring

### Network & Access

- **IP Address:** 192.168.1.103
- **SSH Port:** Templated via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN:** Templated via `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`
- **LLM API Endpoint:** `192.168.1.103:8080`

### Service Management

The `llama-server` runs as a systemd service. The unit file path is resolved from inventory at deploy time. To manage:

```bash
# Check status
systemctl status <llm-unit>

# Restart service
systemctl restart <llm-unit>

# View logs
journalctl -u <llm-unit> -f
```

### Infrastructure-as-Code Flow

1. **Inventory source:** `~/homelab-iac/inventory.json` holds node-specific values (IP, RAM, OS, ports, units).
2. **Profile declaration:** `profile_infra.yaml` references inventory via `${INVENTORY.*}` templates.
3. **Hardware facts:** `homelab-iac/hardware/maynard-z170n-gaming-5.yaml` stores discovered hardware details (DIMM layout, BIOS version, board vendor).
4. **Discovery refresh:** The `detected` fields are machine-observed and read-only, refreshed by automated discovery runs.

### GPU Considerations

The GTX 1080 Ti (Pascal architecture, 11 GB VRAM) is the sole accelerator. This constrains model size to approximately 7B parameters at Q4 quantization—consistent with the currently loaded `qwen2.5-coder-7b`. The node's tier-1 designation reflects its role as the fastest available inference endpoint for latency-sensitive tasks within the homelab.

### Expansion Path

- **RAM:** Two empty DIMM slots available (up to 64 GB total). Adding modules would benefit CPU-side inference or larger context windows.
- **Future role:** The `code-scout` designation implies potential additional services (e.g., static analysis, code review pipelines) that may require new systemd units or Docker containers.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain address of a host (e.g., `maynard.homelab.local`) |
| **IaC** | Infrastructure as Code—managing servers via declarative config files rather than manual setup |
| **LLM** | Large Language Model—AI model trained on text to generate/comprehend language |
| **MT/s** | Mega Transfers per second—memory bandwidth speed metric |
| **RAM** | Random Access Memory—volatile working memory for running processes |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access |
| **systemd** | Linux init system and service manager; handles starting/stopping daemons |
| **VRAM** | Video RAM—dedicated memory on a GPU, critical for model loading |
| **Drift** | Discrepancy between declared intent (`defined`) and observed reality (`detected`) |
| **Tier-1-fast-tactician** | Homelab role label: fastest inference node for quick, tactical responses |
| **Bare-metal** | Running directly on hardware without a hypervisor or VM layer |
| **Zero drift** | Perfect alignment between what's declared and what's actually running |
| **Q4 quantization** | 4-bit weight compression reducing model size/VRAM needs at slight quality cost |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:21 PM EST.*
