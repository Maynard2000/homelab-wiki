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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined, detected, or planned for this node.

### Loaded Models

None. The `loaded_models` array is empty. This is by design — `ai-master` is an orchestration node, not an inference node.

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is managed via a systemd unit:

- **Unit name:** `raphael-web.service`
- **Port:** `8090`
- **State:** `enabled` (starts on boot)

The unit is defined in `profile_infra.yaml` under `nodes.ai-master.services.defined` and confirmed running under `nodes.ai-master.services.detected`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with the canonical inventory snapshot at `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative intent document, using `defined` / `detected` / `future` state semantics:

- **Defined:** Operator-authored intent; authoritative.
- **Detected:** Machine-observed reality; read-only, refreshed by discovery.
- **Future:** Planned work; excluded from drift calculations.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | `control-plane`, `ansible-orchestrator` | `control-plane`, `ansible-orchestrator` | none |
| Services | `raphael-web` | `raphael-web` (running) | none |

All dimensions are in sync. No remediation playbooks are needed for this node.

### Fleet Context

`ai-master` sits alongside the following nodes, none of which run on this machine:

| Node | Role | Accelerator |
|---|---|---|
| `agx-orin` | edge-ai-worker | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | GTX 1080 Ti |
| `pihole` | DNS/filtering | none |
| `orin-nano` | (registered) | (varies) |

`ai-master` does not host inference services, vector databases, or RAG endpoints. Those are distributed across `agx-orin` (Qdrant, Raphael-RAG, llama-server) and `maynard-Z170N-Gaming-5` (llama-server with `qwen2.5-coder-7b`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. `ai-master` is the node that runs these playbooks. |
| **Control Plane** | The management layer of a system — the component that orchestrates, configures, and monitors other nodes rather than doing direct work itself. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. `ai-master` has zero drift. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `ai-master.home.local`) that uniquely identifies a host on the network. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. `ai-master` has none. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files (YAML, JSON) rather than manual processes. |
| **Inventory (Ansible)** | A structured list of hosts and their variables that Ansible uses to target and configure machines. Stored in `inventory.json`. |
| **Orchestrator** | A system or role that coordinates and automates the deployment, scaling, and management of other services or nodes. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. Issued from `ai-master`. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with a vector database to ground responses in external knowledge. Hosted on `agx-orin`, not here. |
| **Raphael Web UI** | The operator-facing dashboard served by `raphael-web.service` on port `8090`. The primary interface for interacting with the homelab. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Manages `raphael-web.service` on `ai-master`. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. The architecture of `ai-master`. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 06:27 AM EST.*
