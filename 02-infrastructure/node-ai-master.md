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
| Systemd unit | `raphael-web.service` |
| State | `enabled` (defined) / `running` (detected) |

`raphael-web` is the operator-facing web dashboard for the homelab. It is the only service declared in `profile_infra.yaml` for this node. The service is defined as `enabled` in the desired state and confirmed `running` in detected state, with zero drift.

### Endpoint & Connectivity

| Property | Value |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |
| Registered | `true` |

All endpoint values resolve from `inventory.json`. The node is reachable via SSH on its configured port and is registered in the homelab inventory.

### State Semantics

The node follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined**: Operator-authored intent; authoritative. Both roles (`control-plane`, `ansible-orchestrator`) and the `raphael-web` service are declared here.
- **Detected**: Machine-observed reality; read-only, refreshed by discovery. Both roles and the service are confirmed running.
- **Future**: Planned work; excluded from drift calculations. Currently empty — no planned additions for roles, services, or models.

## Deployment & Wiring

### Systemd Unit

The `raphael-web` service runs as a systemd unit (`raphael-web.service`) with state `enabled`, meaning it starts automatically on boot. The init system is resolved dynamically from inventory (`${INVENTORY.ai-master.init}`).

### Port Map

| Service | Port | Unit |
|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` |

Port 8090 is the sole externally-facing port on this node. No other services, containers, or listeners are declared.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are executed against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative intent document, with an inventory snapshot timestamp of `2026-12-03T13:50:21Z`.

### Drift Status

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | 2 | 2 | none |
| Services | 1 | 1 | none |
| Models | 0 | 0 | none |

Zero drift across all dimensions. The node is fully aligned with its declared intent.

### Relationship to Other Nodes

`ai-master` does not run inference workloads but depends on the inference nodes for AI capabilities. The fleet's model-serving nodes are:

| Node | Accelerator | Model |
|---|---|---|
| `agx-orin` | Orin (nvgpu) | Qwen4-35B-A3B-UD-IQ4_XS |
| `maynard-Z170N-Gaming-5` | GTX 1080 Ti | qwen2.5-coder-7b |

The `raphael-web` UI on `ai-master` likely consumes APIs exposed by these nodes (e.g., `llama-server` on port 8080, `raphael-rag` on port 8002) to provide the operator dashboard, though no explicit service dependency is declared in `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **Control plane** | The management layer responsible for orchestrating, deploying, and monitoring other nodes — as opposed to doing the actual compute work. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means the system matches its specification exactly. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `ai-master.homelab.local`) that uniquely identifies a node on the network. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. `ai-master` has none. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | The node or tool that coordinates and dispatches tasks (playbooks) to other nodes in the fleet. |
| **RAM** | Random Access Memory — the system's working memory, resolved from inventory as `${INVENTORY.ai-master.ram_gb}`. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents before generating a response. The `raphael-rag` service on `agx-orin` implements this. |
| **Systemd** | The init system and service manager for most modern Linux distributions. Manages unit files like `raphael-web.service`. |
| **Unit** | A systemd unit file that defines how a service starts, stops, and behaves. Here, `raphael-web.service` manages the web dashboard. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs, as opposed to ARM (used by `agx-orin`). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:50 AM EST.*
