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

All endpoint values resolve at runtime from `inventory.json`. The node is registered and reachable.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The Raphael web UI is the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service running on this node. No inference engines, vector databases, or RAG services are hosted here — those live on `agx-orin` (Qdrant on `6333`, Raphael-RAG on `8002`, llama-server on `8080`) and `maynard-Z170N-Gaming-5` (llama-server on `8080`).

### State Semantics

The node's status block follows the homelab's three-state model:

| State | Value |
|---|---|
| `defined` (intent) | `active` |
| `detected` (reality) | `active` |
| `future` (planned) | `active` |
| `drift` | `none` |

Zero drift means the operator's declared intent in `profile_infra.yaml` is fully satisfied by the machine's observed state. No reconciliation playbooks are needed.

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, bound to port `8090`. It is set to `enabled` (starts on boot) and confirmed `running` by discovery. No other systemd units are defined for this node.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) declares the desired state for all nodes, with `ai-master`'s own block defining its two roles and one service.

### Port Map (Fleet Context)

For reference, here is how `ai-master` fits into the broader port landscape:

| Node | Service | Port |
|---|---|---|
| `ai-master` | raphael-web | `8090` |
| `agx-orin` | qdrant | `6333` |
| `agx-orin` | raphael-rag | `8002` |
| `agx-orin` | llama-server | `8080` |
| `maynard-Z170N-Gaming-5` | llama-server | `8080` |

`ai-master`'s port `8090` is unique across the fleet — no conflicts.

### Drift Monitoring

Because drift is `none`, no corrective action is required. The discovery process confirms that both defined roles (`control-plane`, `ansible-orchestrator`) are detected, and the single defined service (`raphael-web`) is running on the expected port. Future roles list is empty, indicating no planned expansion for this node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. |
| **Control plane** | The management layer that orchestrates and coordinates other nodes, as opposed to running workloads itself. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means they match. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel computation, commonly for AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or role that coordinates the deployment and lifecycle of services across multiple machines. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with a vector database to ground responses in external knowledge. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files for services. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of exactly three letters (e.g., GPU, IaC, RAG). |
| **Unit** | In systemd, a unit is a single manageable component (service, mount, timer) defined by a `.service`, `.mount`, or similar file. |
| **Variable interpolation** | Substituting placeholders like `${INVENTORY.ai-master.ip}` with actual values from a data source at parse time. |
| **Vector database** | A database optimized for storing and searching high-dimensional vectors, used in RAG pipelines (e.g., Qdrant). |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:35 AM EST.*
