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

`raphael-web` is the operator-facing web dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and detected as `running`, confirming zero drift. No future services are planned for this node.

### Endpoint & Connectivity

| Property | Value |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All endpoint values resolve from `inventory.json`. The node is registered (`registered: true`) and reachable via SSH for Ansible playbook execution.

### State Semantics

The homelab uses a three-state model defined in `profile_infra.yaml`:

- **Defined** — Operator-authored intent; authoritative.
- **Detected** — Machine-observed reality; read-only, refreshed by discovery.
- **Future** — Planned work; excluded from drift calculations.

For `ai-master`, defined and detected states are identical across all dimensions. The `future` arrays for roles, services, and status are all empty, meaning no changes are planned.

## Deployment & Wiring

### Systemd Unit

The service runs as a systemd unit named `raphael-web.service`. The node's init system is resolved from `${INVENTORY.ai-master.init}`, which in a standard x86_64 Linux deployment will be `systemd`. The unit is set to `enabled`, ensuring it starts on boot.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port 8090 is the only application-level port. SSH access is used for Ansible orchestration and remote management.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are executed against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state document, with an inventory snapshot timestamped `2026-12-03T13:50:21Z`.

### Relationship to Other Nodes

`ai-master` does not run inference workloads but depends on the inference nodes for AI capabilities:

| Node | Role | Key Service |
|---|---|---|
| `agx-orin` | tier-2-deep-strategist | `llama-server` (`:8080`) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | `llama-server` (`:8080`) |

The `raphael-web` UI on `ai-master` likely proxies or references these inference endpoints to provide a unified dashboard, though the web service itself handles no model loading (`loaded_models: []`).

### Drift Monitoring

Drift is computed by comparing `defined` vs. `detected` states. For `ai-master`, drift is **none** — the node is exactly as intended. This is verified across:

- **Status**: defined `active`, detected `active`
- **Roles**: both lists contain `control-plane` and `ansible-orchestrator`
- **Services**: `raphael-web` on port `8090` is defined and detected as running

No remediation playbooks are needed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. |
| **Control plane** | The management layer that orchestrates and monitors other nodes, as opposed to running workloads directly. |
| **Drift** | The difference between the operator's defined intent and the machine's detected actual state. Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and configuration of other systems. |
| **RAM** | Random Access Memory — the system's working memory, measured here in gigabytes. |
| **RAG** | Retrieval-Augmented Generation — a technique combining LLM responses with retrieved knowledge base content. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access, used here for Ansible execution. |
| **Systemd** | The default init system and service manager on most modern Linux distributions. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of exactly three letters (e.g., GPU, RAM, SSH). |
| **Unit** | In systemd, a unit is a single manageable component (service, timer, mount, etc.) defined in a `.service` or similar file. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:47 AM EST.*
