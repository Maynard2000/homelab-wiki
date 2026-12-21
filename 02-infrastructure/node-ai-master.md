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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable via SSH on its configured port and is registered in the homelab inventory with `registered: true`.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node. No inference engines (`llama-server`), vector databases (`qdrant`), or RAG endpoints (`raphael-rag`) are hosted here; those live on `agx-orin` and `maynard-Z170N-Gaming-5`.

### State Semantics

The node follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `ai-master`, defined and detected states are fully aligned. The `future` list is empty for both roles and services, meaning no planned changes are tracked.

## Deployment & Wiring

### Systemd Unit

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts automatically on boot. The detected state confirms it is currently `running` on port `8090`. No additional systemd units are defined for this node.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued to the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative state document, with the latest inventory snapshot timestamped `2026-12-03T13:50:21Z`.

### Network Wiring

| Node | Role | Key Ports |
|---|---|---|
| `ai-master` | control-plane | `8090` (raphael-web) |
| `agx-orin` | edge-ai-worker | `6333`, `8002`, `8080` |
| `maynard-Z170N-Gaming-5` | inference | `8080` (llama-server) |

`ai-master` communicates with inference nodes to dispatch workloads and aggregate status. It does not expose inference ports itself. The Raphael web UI on port `8090` is the primary operator access point.

### Drift Monitoring

Drift is calculated by comparing `defined` vs. `detected` states across roles, services, and overall status. For `ai-master`, drift is **none** across all dimensions. This clean state means no reconciliation playbooks are needed — the node is operating exactly as declared.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **Control plane** | The management layer that orchestrates and monitors other nodes, as opposed to running workloads directly. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **Orchestrator** | A system or node that coordinates and automates tasks across other machines. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern that combines a language model with a vector database for grounded responses. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files for services. |
| **Unit** | A systemd unit file defines how a service starts, stops, and behaves (e.g., `raphael-web.service`). |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:22 AM EST.*
