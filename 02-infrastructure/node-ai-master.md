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

[Drift](/glossary#drift) status is **none** — defined intent matches detected reality across all dimensions (status, roles, services).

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

All endpoint values are resolved at runtime from `inventory.json`. The IaC repo lives at `~/homelab-iac` and the inventory snapshot is dated `2026-12-03T13:50:21Z`.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the [Raphael](/glossary#raphael) web UI — the operator-facing dashboard for the homelab. It is the only service defined, detected, and running on this node. No future services are planned.

### State Semantics

The node follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined** — Operator-authored intent; authoritative.
- **Detected** — Machine-observed reality; read-only, refreshed by discovery.
- **Future** — Planned work; excluded from drift calculations.

For `ai-master`, defined and detected states are in perfect alignment. Both roles (`control-plane`, `ansible-orchestrator`) and the single service (`raphael-web`) match across dimensions. The `future` arrays are empty, and drift is `none`.

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts on boot. The detected state confirms it is currently `running` on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository (`~/homelab-iac`) contains:

- `profile_infra.yaml` — the canonical infrastructure profile defining all nodes, roles, services, and state.
- `inventory.json` — the live inventory source providing IP addresses, RAM, OS details, and other runtime-resolved values.
- `ARCHITECTURE.md` — high-level architecture documentation.

Playbooks target the other registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`) to configure services, deploy models, and manage lifecycle. The `ai-master` node itself is configured through the same Ansible pipeline but hosts only the control-plane tooling and the Raphael web dashboard.

### Network Topology

`ai-master` communicates with the fleet over SSH. Its own SSH port is resolved from `${INVENTORY.ai-master.ssh_port}`. The Raphael web UI is accessible on port `8090`. No other ports are defined or detected on this node.

### Fleet Context

For reference, here is where `ai-master` sits relative to the other compute nodes:

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |

`ai-master` does not run any LLM or inference workloads. Its `loaded_models` list is empty, confirming it is purely an orchestration and management node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool used here to configure and manage all homelab nodes via playbooks and inventory files. |
| **Control Plane** | The management layer of a system — responsible for orchestration, configuration, and lifecycle decisions rather than direct workload execution. |
| **Drift** | The divergence between defined intent (what the operator wants) and detected reality (what the machine is actually doing). `ai-master` has zero drift. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference. `ai-master` has none. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model capable of text generation and reasoning, run on the GPU-equipped nodes, not on `ai-master`. |
| **Orchestrator** | The component or node that coordinates and automates tasks across multiple systems — here, `ai-master` runs Ansible playbooks against the fleet. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAM** | Random Access Memory — the node's memory capacity, resolved dynamically from `inventory.json`. |
| **Raphael** | The custom web UI and RAG system for this homelab. The web component (`raphael-web`) runs on `ai-master` at port `8090`. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern that combines a language model with a knowledge retrieval system (e.g., Qdrant vector DB) to ground responses in factual data. |
| **SSH** | Secure Shell — the protocol used for remote command execution and file transfer between nodes. |
| **Systemd** | The init system and service manager on Linux — responsible for starting, stopping, and managing daemons like `raphael-web.service`. |
| **x86_64** | The 64-bit CPU architecture used by Intel and AMD processors — the architecture of `ai-master` and `maynard-Z170N-Gaming-5`. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:49 PM EST.*
