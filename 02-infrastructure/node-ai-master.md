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

```
loaded_models: []
```

The empty model list is intentional. `ai-master` is not an inference node. Model serving is handled by:

- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` (GTX 1080 Ti)
- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (Jetson AGX Orin)

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed by the node's init system (resolved from `${INVENTORY.ai-master.init}`). The unit is set to `enabled`, meaning it starts on boot. The detected state confirms it is actively running on port `8090`.

### Ports

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (operator browser) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (Ansible control) |

Port `8090` is the only application-facing port. SSH access is used by Ansible to push playbooks and by the operator for direct management.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-state model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is **none** across all dimensions.

### Playbook & Inventory Wiring

The node's configuration in `profile_infra.yaml` uses variable interpolation (e.g., `${INVENTORY.ai-master.ram_gb}`) to pull live values from `inventory.json`. This keeps hardware specs, addresses, and other mutable facts in a single source of truth while `profile_infra.yaml` defines roles, services, and state expectations.

No future roles or services are planned for `ai-master`. The node is in steady-state operation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote machines using YAML-based playbooks. |
| **Control plane** | The management layer that orchestrates and coordinates other nodes, as opposed to running workloads directly. |
| **Drift** | The difference between *defined* intent (what should be) and *detected* reality (what is). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel computation, commonly for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The process that starts and manages services on boot (e.g., `systemd`, `sysvinit`). |
| **Inventory** | A structured file (typically JSON or YAML) listing all managed hosts, their addresses, and connection details. |
| **Orchestrator** | A system or node that coordinates the deployment and lifecycle of services across multiple machines. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAG** | Retrieval-Augmented Generation — a technique combining a language model with a vector database to ground responses in external knowledge. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The default init system and service manager on most modern Linux distributions. |
| **Variable interpolation** | Substituting placeholders like `${INVENTORY.ai-master.ip}` with actual values from a source file at parse time. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:32 AM EST.*
