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

All address fields resolve at runtime from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the Raphael web UI — the operator-facing dashboard for the homelab. It is the only service on this node, consistent with the node's orchestration-only role. No inference servers (`llama-server`), vector databases (`qdrant`), or RAG endpoints (`raphael-rag`) are defined or detected here; those live on the GPU nodes.

### Model Workloads

`loaded_models: []` — no models are loaded. This is by design. The node's `future` list is also empty, confirming no plans to add inference workloads.

## Deployment & Wiring

### Systemd

The `raphael-web.service` unit is defined with `state: enabled`, meaning it starts on boot. Detection confirms it is currently `running` on port `8090`. No other systemd units are defined for this node.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with the inventory snapshot dated `2026-12-03T13:50:21Z`. The `profile_infra.yaml` file serves as the authoritative state manifest, using a three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

For `ai-master`, defined and detected states are fully aligned across all dimensions, yielding `drift: none`.

### Fleet Position

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

`ai-master` sits above the inference tier — it does not serve tokens or embeddings. It manages the machines that do.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled files rather than manual configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel workloads like AI inference. |
| **RAM** | Random Access Memory — the node's working memory, resolved dynamically from inventory. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents before generating a response. |
| **SSH** | Secure Shell — the encrypted protocol used for remote terminal access and Ansible communication. |
| **Systemd** | The init system and service manager on modern Linux; handles starting, stopping, and enabling services. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage fleets of machines over SSH. |
| **Drift** | The difference between defined intent and detected reality. Zero drift means the system matches its declared state. |
| **Control plane** | The management layer that orchestrates other nodes, as opposed to the data plane which handles actual workloads. |
| **Orchestrator** | The role responsible for coordinating configuration, deployment, and lifecycle across multiple machines. |
| **Inventory** | A JSON file (`inventory.json`) that stores live addresses, specs, and connection details for every node. |
| **Playbook** | An Ansible YAML file containing a set of tasks executed against target nodes. |
| **Tier-1 / Tier-2** | Inference hierarchy: tier-1 nodes handle fast, latency-sensitive tasks; tier-2 nodes handle deeper, more complex reasoning. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:50 PM EST.*
