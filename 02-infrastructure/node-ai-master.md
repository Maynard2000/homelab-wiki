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

The `raphael-web` service is the operator-facing dashboard — the web UI through which the homelab owner interacts with the fleet. It is defined as `enabled` in `profile_infra.yaml` and detected as `running`, confirming zero drift on service state.

No other services are defined, detected, or planned for this node. Its `future` arrays for both roles and services are empty.

### Model Workloads

`loaded_models: []` — this node hosts no LLM or inference models. For comparison:

| Node | Model | Port |
|---|---|---|
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | `8080` |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS` | `8080` |

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, with `inventory.json` as the single source of truth for node addresses, credentials, and hardware specs. The `profile_infra.yaml` file declares the desired state for every node — roles, services, and drift expectations — and references `inventory.json` for runtime variable resolution.

The inventory snapshot timestamp is `2026-12-03T13:50:21Z`, meaning the declared state was last reconciled against detected reality at that point.

### State Semantics

The homelab uses a three-state model defined in `profile_infra.yaml`:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

Drift is calculated by comparing `defined` against `detected`. For `ai-master`, drift is **none** across all categories — status, roles, and services all match.

### Systemd & Ports

The sole service unit is `raphael-web.service`, bound to port `8090`. This is the only network-facing service on the node. SSH access uses the port defined in `${INVENTORY.ai-master.ssh_port}`.

### Drift Monitoring

Because `ai-master` is the orchestrator, drift-free status here is critical — any divergence between declared and detected state would propagate incorrect configuration to downstream nodes. The current clean drift status confirms the control plane is operating as intended.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.lan`) |
| **LLM** | Large Language Model — AI models trained on text data for generation and reasoning tasks |
| **RAM** | Random Access Memory — volatile working memory; measured in GB here |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, used here for AI inference |
| **Drift** | Divergence between declared intent (`defined`) and observed reality (`detected`) |
| **Orchestrator** | The node or tool that coordinates configuration and deployment across multiple machines |
| **Control Plane** | The management layer that directs other nodes, as opposed to the data plane that handles workloads |
| **Systemd** | The init system and service manager for Linux; `.service` units are managed by it |
| **Playbook** | An Ansible file containing a list of tasks to automate configuration on target nodes |
| **Inventory** | The `inventory.json` file listing all nodes, their addresses, and hardware specs |
| **x86_64** | The 64-bit processor architecture used by most Intel/AMD desktop and server CPUs |
| **aarch64** | The 64-bit ARM processor architecture, used by the Jetson AGX Orin and Orin Nano |

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:15 AM EST.*
