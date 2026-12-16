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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in the profile and confirmed `running` in detection, contributing to the zero-drift status.

No other services are defined, detected, or planned for this node.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not host any LLM or inference model. Model workloads are assigned to:

- **`agx-orin`** — `Qwen4-35B-A3B-UD-IQ4_XS` (currently unreachable)
- **`maynard-Z170N-Gaming-5`** — `qwen2.5-coder-7b` (active)

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed by the node's init system (resolved from `${INVENTORY.ai-master.init}`, typically `systemd`). The unit is set to `enabled`, meaning it starts on boot. Detection confirms it is currently `running` on port `8090`.

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the only application-level port. SSH access is available on the configured port for Ansible orchestration and operator access.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with inventory sourced from `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, tracking defined intent, detected reality, and future plans for every node.

The inventory snapshot timestamp is `2026-12-03T13:50:21Z`, indicating the last full discovery cycle.

### Drift & State Semantics

The profile uses a three-state model:

- **Defined** — operator-authored intent; authoritative
- **Detected** — machine-observed reality; read-only, refreshed by discovery
- **Future** — planned work; excluded from drift calculations

For `ai-master`, all three states align: `active` across defined, detected, and future. Drift is `none`. No remediation playbooks are needed.

### Fleet Position

`ai-master` is one of several registered nodes in the homelab. It sits at the management tier, distinct from:

- **Tier-1 inference** (`maynard-Z170N-Gaming-5`) — fast tactical LLM serving
- **Tier-2 inference** (`agx-orin`) — deep strategic reasoning, edge AI
- **Edge/IoT** (`orin-nano`, `pihole`) — lightweight services

This separation ensures the control plane remains responsive and unencumbered by GPU memory pressure or model loading latency.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.lan`) |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and command execution |
| **Drift** | Divergence between defined intent (what should be) and detected reality (what is); zero drift means perfect alignment |
| **Orchestrator** | The node or tool that coordinates and automates configuration across multiple machines |
| **Control Plane** | The management layer responsible for directing, monitoring, and configuring other nodes |
| **LLM** | Large Language Model — a neural network trained on text, used for inference tasks like chat or code generation |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, commonly used for AI inference |
| **Systemd** | The default init system and service manager on most modern Linux distributions |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage fleets of machines over SSH |
| **Inventory** | The structured record (JSON/YAML) of all known hosts, their endpoints, hardware, and roles |
| **Profile** | A declarative manifest (`profile_infra.yaml`) capturing defined, detected, and future state for each node |
| **Raphael** | The custom web UI and RAG system serving as the operator dashboard for this homelab |
| **RAG** | Retrieval-Augmented Generation — a technique combining LLM inference with document retrieval for grounded answers |
| **x86_64** | The 64-bit instruction set architecture used by most desktop and server CPUs (Intel/AMD) |

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:43 PM EST.*
