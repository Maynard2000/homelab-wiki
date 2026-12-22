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

[Drift](/glossary#drift) status is **none** — defined intent matches detected reality across all dimensions (status, roles, services).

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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable via SSH on its configured port and is registered in the homelab inventory (`registered: true`).

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` (systemd intent) and detected as `running` (observed reality), confirming zero drift on the service layer.

No other services are defined, detected, or planned for this node. The `future` arrays for both services and roles are empty, meaning no additional workloads are scheduled here.

### Loaded Models

```
loaded_models: []
```

The node carries **zero models**. This is by design — `ai-master` is the brain, not the muscle. Model inference is handled by:

- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on the Jetson AGX Orin GPU
- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on a GTX 1080 Ti

## Deployment & Wiring

### Systemd Unit

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`). The unit is set to `enabled`, meaning it starts automatically on boot. The detected state confirms it is currently `running` on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the only application-level port. SSH access uses the configured port from inventory. No other inbound ports are defined or detected.

### Drift Monitoring

The node's status is tracked across three dimensions:

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | 2 roles | 2 roles | none |
| Services | 1 service | 1 service | none |

All three dimensions are in perfect alignment. The `state_semantics` in `profile_infra.yaml` define `defined` as operator-authored intent (authoritative) and `detected` as machine-observed reality (read-only, refreshed by discovery). Future state is excluded from drift calculations.

### Relationship to Other Nodes

`ai-master` does not directly serve inference traffic. Instead, it orchestrates the fleet:

| Node | Role | Relationship |
|---|---|---|
| `ai-master` | control-plane | Orchestrates all |
| `agx-orin` | edge-ai-worker | Managed by ai-master |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Managed by ai-master |

The architecture follows a hub-and-spoke model where `ai-master` is the hub, issuing Ansible playbooks and maintaining the declarative state of all registered nodes through `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing systems via playbooks (YAML-based scripts). |
| **Control Plane** | The management layer of a system responsible for orchestration, configuration, and lifecycle — as opposed to the data plane, which handles actual workloads. |
| **Drift** | The difference between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). Zero drift means intent and reality are aligned. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **HTTP** | HyperText Transfer Protocol — the foundation of data communication on the web. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and management of other systems. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote login and command execution over a network. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **TCP** | Transmission Control Protocol — a core protocol providing reliable, ordered, and error-checked delivery of data between networks. |
| **Unit** | In systemd, a unit is a configuration file that defines a system resource (service, mount, timer, etc.) and how it should be managed. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:05 AM EST.*
