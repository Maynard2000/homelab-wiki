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
| Registered | `true` |

### Service: raphael-web

The single service running on this node:

| Property | Value |
|---|---|
| Name | `raphael-web` |
| Port | `8090` |
| Unit | `raphael-web.service` |
| State | enabled |
| Detected state | running |

This is the operator-facing web dashboard for the Raphael system. It is the only service defined and detected on `ai-master`.

### Status & Drift

| Dimension | Defined | Detected | Future |
|---|---|---|---|
| Status | active | active | active |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | — |
| Services | raphael-web | raphael-web | — |
| Drift | **none** | | |

No drift exists. The node's declared intent in `profile_infra.yaml` is fully satisfied by observed reality.

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |

Port 8090 is the sole externally-facing port on this node, serving the Raphael web UI.

### Systemd

The service is managed via a dedicated systemd unit:

- **Unit name:** `raphael-web.service`
- **State:** `enabled` (starts on boot)
- **Detected:** running

No other systemd units are defined for this node in `profile_infra.yaml`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are executed against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with the inventory source at `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative intent document, with an inventory snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow the homelab convention:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

### Relationship to Other Nodes

`ai-master` does not run inference workloads but depends on the inference nodes for model serving. The fleet topology:

| Node | Role | GPU |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

The Raphael web UI on port 8090 aggregates and presents information from these nodes, making `ai-master` the single pane of glass for the operator.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `ai-master.home.local`). |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means the system matches its specification. |
| **Orchestrator** | The node or tool responsible for automating configuration and deployment across multiple machines. Here, `ai-master` runs Ansible playbooks. |
| **systemd** | The init system and service manager for Linux. Services are defined as `.service` units that can be enabled to start on boot. |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference. `ai-master` has none. |
| **Control plane** | The management layer of a system that handles configuration, monitoring, and orchestration, as opposed to the data plane which handles actual workloads. |
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage machines over SSH. |
| **inventory.json** | The machine-readable file listing all nodes, their IPs, SSH ports, and hardware specs. Referenced by `profile_infra.yaml` for variable interpolation. |
| **profile_infra.yaml** | The authoritative intent document defining each node's roles, services, hardware, and expected state. Schema version 1.0. |
| **Raphael** | The homelab's AI-assisted management system. The web UI (`raphael-web`) provides the operator dashboard. |
| **Loaded models** | AI/LLM models currently resident in memory on a node. `ai-master` has none — it orchestrates but does not infer. |

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:49 PM EST.*
