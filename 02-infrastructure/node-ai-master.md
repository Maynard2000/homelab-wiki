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

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is currently running on port `8090`. No other services are defined, detected, or planned for this node.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design — `ai-master` is the orchestration brain, not an inference worker. Model serving is handled by:

- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` (GTX 1080 Ti)
- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (Jetson AGX Orin)

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is `raphael-web.service`, running on port **8090**. It is enabled at boot and confirmed running by discovery. No other systemd units are declared in the node's profile.

### Ports

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (operator browser) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (Ansible, admin) |

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with inventory sourced from `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) defines the declarative intent for every node, and discovery refreshes the `detected` state. Drift is computed by comparing `defined` vs. `detected` — `future` entries are excluded from drift calculations.

### Drift Status

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 | none |

Zero drift across all dimensions. The node is fully converged.

### Playbook & Inventory Context

The homelab IaC repo (`~/homelab-iac`) contains:

- **`profile_infra.yaml`** — declarative node profiles (schema `1.0`)
- **`inventory.json`** — live addresses, specs, and credentials
- **`ARCHITECTURE.md`** — fleet architecture documentation

`ai-master` reads from these files to resolve its own configuration and to drive Ansible runs against other nodes. The inventory snapshot timestamp is `2026-12-03T13:50:21Z`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup. |
| **SSH** | Secure Shell — encrypted remote terminal protocol used for admin access and Ansible communication. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `ai-master.home.local`). |
| **Drift** | The difference between what you declared (`defined`) and what the machine actually reports (`detected`). Zero drift means perfect convergence. |
| **Systemd** | The init system and service manager on most modern Linux distros. Services are defined as `.service` unit files. |
| **Ansible** | An agentless automation tool that uses SSH to configure and manage remote machines from a control node. |
| **Control plane** | The node responsible for managing and orchestrating other nodes, rather than running workloads itself. |
| **Orchestrator** | The role of coordinating deployments, configuration, and lifecycle across multiple machines. |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel workloads like AI inference. |
| **Raphael** | The operator-facing web UI for the homelab, served by `raphael-web.service` on port 8090. |
| **Schema version** | A version tag on `profile_infra.yaml` ensuring structural compatibility between tooling and data format. |
| **Inventory** | The JSON file (`inventory.json`) containing live IPs, ports, credentials, and hardware specs for every node. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:17 AM EST.*
