# Compute Node: ai-master

## Purpose & Architecture

`ai-master` is the **control plane and Ansible orchestrator** for the homelab. It is a standard x86_64 machine with no GPU accelerator, serving as the central management node that drives configuration, deployment, and service lifecycle across the rest of the fleet. Its sole defined service is `raphael-web`, the web interface layer, running on port 8090.

Unlike the AI inference nodes (`agx-orin`, `maynard-Z170N-Gaming-5`), `ai-master` carries no model workloads. Its `loaded_models` list is empty. This is intentional: the node's role is orchestration, not computation. It issues playbooks, manages inventory state, and hosts the Raphael web UI that provides the operator-facing dashboard.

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

Hardware model, RAM, OS, init system, and Docker availability are resolved dynamically from `inventory.json` via variable interpolation in `profile_infra.yaml`. The node has no dedicated GPU — all inference work is offloaded to `agx-orin` (Jetson AGX Orin) and `maynard-Z170N-Gaming-5` (GTX 1080 Ti).

### Service: raphael-web

The single service on this node:

| Property | Value |
|---|---|
| Name | `raphael-web` |
| Port | `8090` |
| Unit | `raphael-web.service` |
| State | enabled / running |

`raphael-web` is the operator-facing web dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and detected as `running`, confirming zero drift. No other services are defined or detected on this node.

### Endpoint

| Property | Value |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All endpoint values resolve from `inventory.json` at runtime. The node is registered (`registered: true`) and reachable via SSH on its configured port.

## Deployment & Wiring

### Systemd Unit

The service runs under `raphael-web.service`, a systemd unit file. The unit is set to `enabled`, meaning it starts automatically on boot. The init system for this node is resolved dynamically from `${INVENTORY.ai-master.init}`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |

Port 8090 is the only exposed service port. No inference ports (8080, 8002, 6333) are present on this node — those belong to `agx-orin`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are executed against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative intent document, with an inventory snapshot timestamped `2026-12-03T13:50:21Z`.

### Drift Detection

The state semantics in `profile_infra.yaml` define three layers:

- **Defined**: Operator-authored intent; authoritative.
- **Detected**: Machine-observed reality; read-only, refreshed by discovery.
- **Future**: Planned work; excluded from drift calculations.

For `ai-master`, all three layers align — `defined: active`, `detected: active`, `future: active` — yielding `drift: none`. No remediation playbooks are needed.

### Relationship to Other Nodes

| Node | Role | Key Services |
|---|---|---|
| `ai-master` | control-plane | `raphael-web` :8090 |
| `agx-orin` | edge-ai-worker | `llama-server` :8080, `qdrant` :6333 |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | `llama-server` :8080 |

`ai-master` does not host models or vector databases. It orchestrates them remotely.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **Control Plane** | The management layer responsible for orchestrating, monitoring, and configuring other nodes — as opposed to running workloads itself. |
| **Drift** | The difference between *defined* intent (what should be) and *detected* reality (what is). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **Init System** | The first process started at boot (PID 1) that manages all other services. On Linux, typically `systemd`. |
| **Orchestrator** | A system or node that coordinates and automates tasks across multiple machines. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents before generating a response. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The default init system and service manager on most modern Linux distributions. |
| **Unit** | In systemd, a unit is a single manageable entity (service, mount, timer) defined by a `.service`, `.mount`, or similar file. |
| **Variable Interpolation** | Substituting placeholder values (like `${INVENTORY.ai-master.ip}`) with real values from a data source at runtime. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:06 AM EST.*
