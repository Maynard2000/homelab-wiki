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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable via SSH on its configured port and is registered in the homelab inventory (`registered: true`).

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`), set to `enabled` so it starts on boot, and confirmed `running` by discovery. No other services are defined, detected, or planned on this node.

### State Semantics

The node's status block follows the homelab's three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

For `ai-master`, all three states report `active`, and `future` is an empty list. Drift is **none**, meaning the node is operating exactly as intended with no unplanned changes.

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is `raphael-web.service`, listening on port **8090**. It is enabled at boot and confirmed running. No other systemd units are declared in the infrastructure profile for this node.

### Ports

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (operator access) |
| SSH (configured) | sshd | Inbound (management) |

Port 8090 is the only application-level port. SSH access uses the port defined in `inventory.json` under `ai-master.ssh_port`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state document that Ansible consumes to reconcile defined intent against detected reality.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z** with schema version **1.0**. All variable interpolation (`${INVENTORY.ai-master.*}`) resolves against this snapshot at playbook execution time.

### Relationship to Other Nodes

`ai-master` does not run inference workloads but depends on the inference nodes for AI capabilities:

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |

The control plane coordinates configuration across all nodes but delegates all model serving to the GPU-equipped workers.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled files rather than manual configuration |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.local`) |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **systemd** | The init system and service manager used by most modern Linux distributions; manages which services start at boot and stay running |
| **Ansible** | An automation tool that uses YAML-based playbooks to configure and manage multiple machines from a central orchestrator |
| **Drift** | The difference between defined intent (what should be) and detected reality (what is); drift-free means they match |
| **Control plane** | The management layer that orchestrates and configures other nodes, as opposed to running workloads itself |
| **Orchestrator** | The node or process that coordinates actions across multiple machines — in this case, Ansible playbooks issued from `ai-master` |
| **GPU / nvgpu** | Graphics Processing Unit — a hardware accelerator for parallel computation; `nvgpu` refers to NVIDIA's GPU driver stack |
| **Inference** | Running a trained AI model to produce outputs (e.g., text generation); distinct from training |
| **Inventory (Ansible)** | A structured list of managed hosts and their variables, used by Ansible to know what to configure |
| **Variable interpolation** | Substituting placeholders like `${INVENTORY.ai-master.ip}` with real values from a data source at runtime |
| **Playbook** | A YAML file in Ansible that defines a set of tasks to execute on target hosts |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web.service` on port 8090 |

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:17 AM EST.*
