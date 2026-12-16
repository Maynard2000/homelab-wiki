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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable and confirmed active by discovery.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by detection. No other services are defined, detected, or planned.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not host any LLM or inference workloads. Model serving is handled exclusively by:

- **`agx-orin`** — `llama-server` on port `8080` (Qwen4-35B-A3B-UD-IQ4_XS)
- **`maynard-Z170N-Gaming-5`** — `llama-server` on port `8080` (qwen2.5-coder-7b)

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed via systemd (the init system resolved from inventory). It is configured as `enabled`, meaning it starts automatically on boot. The service binds to port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) defines the desired state for every node in the fleet, using a three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is `none` across all dimensions.

### Network Topology

`ai-master` occupies a central position in the fleet. It does not expose inference endpoints, so it is not in the hot path for model requests. Its network exposure is limited to:

- **SSH** (for Ansible orchestration and operator access)
- **Port `8090`** (Raphael web UI)

The architecture follows a hub-and-spoke model where `ai-master` manages the other nodes but does not proxy their traffic.

### State Semantics

The snapshot timestamp for the current inventory is `2026-12-03T13:50:21Z`. The state semantics enforce that `defined` is always authoritative — if `detected` diverges, the operator's intent wins and the next playbook run should reconcile the gap. For `ai-master`, no reconciliation is needed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.lan`). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and command execution. |
| **LLM** | Large Language Model — a neural network trained on text that can generate, summarize, and reason about language. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, widely used for AI inference. |
| **Drift** | The divergence between defined (intended) state and detected (actual) state on a node. Zero drift means perfect alignment. |
| **systemd** | The default init system and service manager on most modern Linux distributions. Manages unit files that define how services start, stop, and restart. |
| **Ansible** | An agentless automation tool that uses SSH to configure and manage remote machines from a central control node. |
| **Playbook** | An Ansible file (YAML) containing a set of tasks to automate configuration on target nodes. |
| **Inventory** | The structured list of all managed nodes and their properties, stored in `inventory.json`. |
| **Hub-and-spoke** | A network topology where a central node (hub) manages or coordinates with peripheral nodes (spokes) without routing their direct traffic. |
| **Control plane** | The management layer responsible for orchestrating, monitoring, and configuring other systems — as opposed to the data plane, which handles actual workloads. |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web.service` on port `8090`. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:02 AM EST.*
