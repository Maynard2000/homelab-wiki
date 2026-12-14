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

All endpoint values resolve at runtime from `inventory.json`. The node is registered and reachable — confirmed by its `detected: active` status.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined, detected, or planned for this node.

### Model Workloads

`loaded_models: []` — this node hosts zero inference models. It is purely an orchestration and UI host.

## Deployment & Wiring

### Systemd Unit

The `raphael-web` service runs as a systemd unit (`raphael-web.service`). The unit is declared `enabled`, meaning it starts on boot. The detected state confirms it is actively running on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with the inventory snapshot dated `2026-12-03T13:50:21Z`. The `profile_infra.yaml` file serves as the authoritative state manifest, using a three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

### Drift Status

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 | none |

Zero drift across all dimensions. The node is fully converged — what the operator declared is exactly what the machine reports.

### Fleet Context

`ai-master` sits alongside the following nodes, none of which run on this host:

| Node | Role | Accelerator |
|---|---|---|
| `agx-orin` | edge-ai-worker | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | GTX 1080 Ti |
| `orin-nano` | registered | per inventory |
| `pihole` | registered | none |

The control plane manages all of these via Ansible, but hosts none of their workloads locally.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote machines using YAML-based playbooks. |
| **Control plane** | The node responsible for managing, orchestrating, and monitoring other nodes — it does not run workloads itself. |
| **Drift** | A mismatch between the operator's declared intent (`defined`) and what the machine actually reports (`detected`). Zero drift means full convergence. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Inventory** | A JSON file (`inventory.json`) containing live addresses, specs, and connection details for all nodes. |
| **Orchestrator** | The role of coordinating and automating tasks across multiple machines — here, specifically via Ansible. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web` on port `8090`. |
| **SSH** | Secure Shell — the protocol used for encrypted remote terminal access to machines. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages services via unit files. |
| **Unit file** | A systemd configuration file (e.g., `raphael-web.service`) that defines how a service starts, stops, and behaves. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:37 AM EST.*
