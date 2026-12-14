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

This is the operator-facing web dashboard for the Raphael system. No other services are defined, detected, or planned for this node.

### Loaded Models

None. The `loaded_models` array is empty. This is by design — `ai-master` is an orchestration node, not an inference node.

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is managed via a systemd unit:

- **Unit:** `raphael-web.service`
- **Port:** `8090`
- **State:** `enabled` (starts on boot) and confirmed `running` at detection time

No other systemd units are declared in `profile_infra.yaml` for this node.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

| Tier | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

Drift is calculated by comparing `defined` against `detected`. For `ai-master`, drift is **none** — all three dimensions (status, roles, services) are in alignment.

### Network Exposure

The only network-exposed service is `raphael-web` on port `8090`. SSH access is available on `${INVENTORY.ai-master.ssh_port}` for Ansible and administrative use. No inference ports (e.g., `8080` for llama-server, `6333` for Qdrant) are present on this node.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|---|---|---|
| `agx-orin` | edge-ai-worker | Managed by ai-master; currently unreachable (drift: present) |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Managed by ai-master; active, running qwen2.5-coder-7b |
| `pihole` | DNS | Managed by ai-master |

`ai-master` does not host inference services itself but orchestrates their deployment and monitors their state through the `profile_infra.yaml` manifest and Ansible discovery runs.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **Control plane** | The management layer that orchestrates, configures, and monitors other nodes without running primary workloads itself. |
| **Drift** | The difference between `defined` (intended) state and `detected` (actual) state. Zero drift means the system matches its desired configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **Inventory** | In Ansible, a structured list of managed nodes and their connection details. Here, `inventory.json` holds live addresses and specs. |
| **Orchestrator** | A system or role that coordinates and automates the deployment and lifecycle of services across multiple nodes. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The default init system and service manager on most modern Linux distributions; manages daemons via unit files. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from initial letters (e.g., IaC, FQDN). |
| **Unit file** | A systemd configuration file (`.service`, `.timer`, etc.) that defines how a service starts, stops, and behaves. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:31 AM EST.*
