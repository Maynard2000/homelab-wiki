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

This is the Raphael web UI — the operator-facing dashboard for the homelab. It is the only service on this node, consistent with its orchestration-only role. No inference engines (`llama-server`), vector databases (`qdrant`), or RAG services (`raphael-rag`) are deployed here; those run on the edge and inference nodes.

### Model Workloads

`loaded_models: []` — no models are loaded. This is by design. The node's `future` array is also empty, confirming no plans to add model-serving workloads.

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) in the `enabled` state, meaning it starts automatically on boot. The detected state confirms it is currently `running` on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

### Drift & Health

All three status dimensions (`defined`, `detected`, `future`) report `active`, and drift is `none`. This means the node is fully aligned: what the operator intends matches what the machine is actually doing.

### Fleet Context

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

`ai-master` sits above the inference tier — it does not serve requests directly but manages the nodes that do.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `host.lan`) that uniquely identifies a machine on the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector store before generating a response, improving factual accuracy. |
| **Drift** | The difference between *defined* intent (what the operator wants) and *detected* reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **Control plane** | The management layer of a system — the node or service responsible for configuring, monitoring, and coordinating other nodes rather than doing direct work. |
| **Ansible orchestrator** | The node from which Ansible playbooks are run to configure and manage other machines in the fleet. |
| **Systemd unit** | A service definition file used by `systemd` (the Linux init system) to start, stop, and monitor daemons. `enabled` means it starts on boot. |
| **GPU / nvgpu** | Graphics Processing Unit — a hardware accelerator optimized for parallel math, used for AI inference. NVIDIA GPUs use the `nvgpu` kernel driver. |
| **Vector store / Qdrant** | A database optimized for storing and searching high-dimensional embeddings. Qdrant is the specific vector database used in this homelab for RAG retrieval. |
| **Playbook** | An Ansible YAML file containing a list of tasks to automate configuration on target nodes. |
| **Inventory** | The `inventory.json` file that defines all nodes, their addresses, hardware specs, and connection details — the single source of truth for the fleet. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:14 AM EST.*
