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

The Raphael web UI is the operator-facing dashboard served on port **8090**. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state — no drift.

### Loaded Models

```
loaded_models: []
```

This node hosts **zero models**. It is purely an orchestration and UI host. Model inference is handled by:

- **`agx-orin`** — Qwen4-35B-A3B-UD-IQ4_XS (port 8080)
- **`maynard-Z170N-Gaming-5`** — qwen2.5-coder-7b (port 8080)

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node push configuration to all registered fleet members. The `profile_infra.yaml` file serves as the single source of truth for node intent (defined state), while detected state is refreshed by discovery runs.

### State Semantics

The homelab uses a three-state model across all nodes:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

Drift is calculated as the delta between `defined` and `detected`. For `ai-master`, drift is **none** — intent and reality are fully aligned.

### Systemd Unit

The sole service unit is `raphael-web.service`, managed by the node's init system (resolved from inventory). It is enabled at boot and listens on port **8090**. No additional units, timers, or cron jobs are declared for this node in the canonical profile.

### Network Exposure

| Port | Service | Exposure |
|---|---|---|
| `8090` | `raphael-web` | Operator dashboard |
| SSH | `sshd` | Management access |

No inference ports (8080, 6333, 8002) are open on this node — those are bound to the GPU-equipped workers.

### Fleet Position

`ai-master` sits at the top of the management hierarchy. It does not participate in the tiered inference architecture (tier-1 fast-tactician, tier-2 deep-strategist). Its job is to keep every other node configured correctly and provide the web interface through which the operator interacts with the fleet.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`). |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means the system matches its specification. |
| **Ansible** | An agentless automation tool that uses SSH and YAML playbooks to configure remote machines from a central control node. |
| **Control plane** | The management layer that orchestrates and configures other nodes, as opposed to the data plane which handles actual workloads. |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system. Units declare how a service starts, restarts, and depends on others. |
| **GPU / Accelerator** | A specialized processor (e.g., NVIDIA GTX 1080 Ti, Jetson Orin) optimized for parallel workloads like AI inference. `ai-master` has none. |
| **Inventory** | A JSON/YAML file listing all managed hosts, their addresses, credentials, and hardware specs — the roster Ansible operates against. |
| **Playbook** | An Ansible YAML file containing ordered tasks that configure or deploy software across target nodes. |
| **x86_64** | The 64-bit instruction set architecture used by most Intel/AMD desktop and server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:34 AM EST.*
