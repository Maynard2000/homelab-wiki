# Compute Node: ai-master

## Purpose & Architecture

`ai-master` is the **control plane and Ansible orchestrator** for the homelab. It is a standard x86_64 machine with no GPU accelerator, serving as the central management node that drives configuration, deployment, and service lifecycle across the fleet. Its primary responsibilities are issuing playbooks, managing inventory state, and hosting the Raphael web UI for the operator-facing dashboard.

Unlike the AI inference nodes (`agx-orin`, `maynard-Z170N-Gaming-5`), `ai-master` carries no model workloads. Its `loaded_models` list is empty — its role is orchestration, not computation. All inference work is offloaded to the GPU-equipped nodes.

### Role Summary

| Role | Status | Notes |
|---|---|---|
| `control-plane` | defined & detected | Active |
| `ansible-orchestrator` | defined & detected | Active |
| future roles | none | No planned additions |

Drift status is **none** — defined intent matches detected reality across all dimensions (status, roles, services).

## Configuration & Components

### Hardware Profile

| Spec | Value |
|---|---|
| Architecture | `x86_64` |
| Accelerator | none |
| RAM | `${INVENTORY.ai-master.ram_gb}` |
| OS | `${INVENTORY.ai-master.os}` |
| Init system | `${INVENTORY.ai-master.init}` |
| Docker | `${INVENTORY.ai-master.docker}` |

Hardware model, RAM, OS, init system, and Docker availability are dynamically resolved from `inventory.json` via variable interpolation in `profile_infra.yaml`. The node has no dedicated GPU — all inference work is offloaded to `agx-orin` (Jetson AGX Orin) and `maynard-Z170N-Gaming-5` (GTX 1080 Ti).

### Endpoint

| Property | Value |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All endpoint values resolve at runtime from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No future services are planned for this node.

### Loaded Models

```
loaded_models: []
```

The list is intentionally empty. `ai-master` does not host any LLM or inference model. Model workloads are distributed to:

- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` (GTX 1080 Ti)
- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (Jetson AGX Orin)

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is managed via systemd:

- **Unit**: `raphael-web.service`
- **Port**: `8090`
- **State**: `enabled` (starts on boot)

The unit is defined in the IaC layer (`profile_infra.yaml`) and its running state is confirmed by discovery. No additional systemd units are declared for this node.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

### Drift Status

```
defined:  active
detected: active
drift:    none
```

All three dimensions — status, roles, and services — are in sync. No remediation is required.

### Relationship to Other Nodes

`ai-master` does not directly serve inference traffic. Instead, it orchestrates the fleet:

| Node | Role | GPU |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

The architecture follows a hub-and-spoke pattern: `ai-master` manages configuration and exposes the dashboard, while GPU nodes handle model inference.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.home.local`). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages daemons and boot-time services. |
| **Drift** | The divergence between *defined* intent (what the operator wants) and *detected* reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **Orchestrator** | A node or tool that coordinates and automates configuration across multiple machines — here, Ansible running from `ai-master`. |
| **Inventory** | A structured record (`inventory.json`) of all known hosts, their addresses, hardware specs, and connection details. |
| **LLM** | Large Language Model — an AI model trained on text data to generate, summarize, or reason about language. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. |
| **Hub-and-spoke** | A network topology where a central node (hub) manages or routes to peripheral nodes (spokes). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Schema version** | A version tag (`1.0`) on `profile_infra.yaml` ensuring parsers and tools interpret the file format correctly. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:13 PM EST.*
