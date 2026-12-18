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

All address and port values resolve at runtime from `inventory.json`. The node is registered and reachable.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing web dashboard for the Raphael system. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state — no drift.

No other services are defined, detected, or planned for this node. Its `future` lists for both roles and services are empty.

### State Semantics

The node's status block follows the homelab's three-state model:

| Dimension | Defined | Detected | Future |
|---|---|---|---|
| Status | `active` | `active` | `active` |
| Drift | — | `none` | — |
| Loaded models | `[]` | `[]` | `[]` |

All three dimensions agree. There is no drift between operator intent and observed reality.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the **Ansible orchestrator** — it is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the canonical inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file references this inventory via `${INVENTORY.ai-master.*}` variable interpolation, meaning `ai-master` both consumes and produces infrastructure state.

### Service Deployment

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) on port `8090`. It is set to `enabled`, meaning it starts on boot. The detected state confirms it is currently `running` on that port.

### Fleet Position

`ai-master` does not run inference workloads. For comparison with the nodes it manages:

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

Inference traffic routes to the GPU nodes. `ai-master` handles configuration, service lifecycle, and the Raphael dashboard.

### Inventory Snapshot

The current inventory snapshot is dated `2026-12-03T13:50:21Z`. The `ai-master` node is registered and its state is fully consistent — no remediation playbooks are needed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **Control plane** | The management layer that orchestrates other nodes rather than running workloads itself. |
| **Drift** | A mismatch between the operator-defined intent (`defined`) and the machine-observed reality (`detected`). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Inventory** | A structured record (`inventory.json`) of all nodes, their addresses, hardware specs, and state. |
| **Orchestrator** | The node or tool that coordinates deployment and configuration across multiple machines. |
| **Playbook** | An Ansible YAML file containing a list of tasks/roles to execute on target nodes. |
| **RAM** | Random Access Memory — the system's working memory, measured here in gigabytes. |
| **Raphael** | The homelab's AI-assisted management system, including the web dashboard hosted on `ai-master`. |
| **SSH** | Secure Shell — the encrypted protocol used for remote terminal access to nodes. |
| **Systemd** | The init system and service manager for Linux; units like `raphael-web.service` are managed by it. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three capital letters (e.g., GPU, RAM, IaC). |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:30 AM EST.*
