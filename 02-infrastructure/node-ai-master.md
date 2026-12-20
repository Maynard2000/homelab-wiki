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

All address fields resolve at runtime from `inventory.json`. The node is registered and reachable — detected status is `active`, matching defined intent.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. No other services are declared or detected on this node.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` is not an inference node. Model workloads are assigned to:

- **`agx-orin`** — `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080`
- **`maynard-Z170N-Gaming-5`** — `qwen2.5-coder-7b` on port `8080`

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across the entire fleet — every other node's `roles`, `services`, and `status` are reconciled through Ansible runs originating here.

The `profile_infra.yaml` file uses a three-state semantics model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is `none` across all dimensions.

### Systemd Unit

The sole service unit is `raphael-web.service`, bound to port `8090`. It is declared `enabled` (starts on boot) and confirmed `running` at discovery time. No additional units, timers, or socket-activated services are configured.

### Network Topology

`ai-master` communicates with the fleet over SSH using the port defined in `inventory.json`. As the orchestrator, it initiates connections outward to all registered nodes. No inbound ports beyond `8090` (Raphael web UI) are declared.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | `control-plane`, `ansible-orchestrator` | same | none |
| Services | `raphael-web:8090` | `raphael-web:8090` running | none |
| Models | `[]` | `[]` | none |

The node is fully converged. No remediation playbooks are needed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled files rather than manual configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **SSH** | Secure Shell — the protocol used for encrypted remote access and command execution between nodes. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means the system matches its specification. |
| **Systemd** | The init system and service manager for modern Linux; manages unit files that define how services start, stop, and restart. |
| **Orchestrator** | A node or tool that automates the configuration and management of other machines — in this case, via Ansible. |
| **Control Plane** | The management layer responsible for directing and coordinating workloads, as opposed to the data plane which handles actual computation. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The JSON file (`inventory.json`) that defines all nodes, their addresses, and hardware specs — the single source of truth for variable interpolation. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:08 AM EST.*
