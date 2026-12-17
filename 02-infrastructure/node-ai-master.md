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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service defined on this node. No future services are planned.

### Loaded Models

```
loaded_models: []
```

The list is intentionally empty. `ai-master` does not run any LLM or inference workloads. Model serving is handled by:

- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` (GTX 1080 Ti)
- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (Jetson AGX Orin)

## Deployment & Wiring

### Systemd

The node uses a standard systemd init system (resolved via `${INVENTORY.ai-master.init}`). The sole service unit is:

- **`raphael-web.service`** — enabled at boot, currently running on port `8090`

No other systemd units are declared in `profile_infra.yaml` for this node.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

### State Semantics

The homelab uses a three-state model across all nodes:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

For `ai-master`, all three states align — `defined: active`, `detected: active`, `future: active` — yielding **drift: none**. This is a clean node with no configuration divergence.

### Network Exposure

Only one port is exposed:

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP (web UI) |

SSH access is available on `${INVENTORY.ai-master.ssh_port}` for Ansible and operator use. No other inbound ports are declared.

### Relationship to Other Nodes

`ai-master` sits at the top of the control hierarchy. It does not participate in the tiered inference architecture:

| Node | Role | GPU |
|---|---|---|
| `ai-master` | control-plane | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

The `ai-master` node orchestrates configuration and service lifecycle for all registered nodes but delegates all model inference to the GPU-equipped machines.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.home.local`) |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference |
| **LLM** | Large Language Model — an AI model trained on text data to generate, summarize, and reason about language |
| **RAM** | Random Access Memory — volatile memory used by a machine for active processes |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart |
| **Ansible** | An automation tool that uses YAML-based playbooks to configure and manage multiple machines from a central orchestrator node |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`); drift-free means the system matches its specification exactly |
| **Control plane** | The management layer responsible for orchestrating, configuring, and monitoring other nodes — as opposed to the data plane, which handles actual workloads |
| **Orchestrator** | A system or node that coordinates and automates the deployment and lifecycle of services across a fleet of machines |
| **Unit** | In systemd, a unit file defines a single service, mount, timer, or other system resource; named with extensions like `.service` |
| **Playbook** | An Ansible file (YAML) containing a list of tasks and configurations to apply to target nodes |
| **Inventory** | The structured list of all managed nodes and their properties, typically stored in JSON or YAML format |
| **Schema version** | A version tag on a configuration file that ensures parsers and tools interpret the structure correctly |

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:17 AM EST.*
