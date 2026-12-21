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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable over SSH on its configured port for Ansible playbook execution and remote management.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The **Raphael Web UI** is the operator-facing dashboard served on port `8090`. It is managed as a systemd unit (`raphael-web.service`) and is the only service running on this node. No inference engines, vector databases, or RAG services are hosted here — those live on `agx-orin` (ports `6333`, `8002`, `8080`) and `maynard-Z170N-Gaming-5` (port `8080`).

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined** (`active`): Operator-authored intent — authoritative.
- **Detected** (`active`): Machine-observed reality — read-only, refreshed by discovery.
- **Future** (`active`): Planned state — excluded from drift calculations.

Since all three states agree, drift is **none**. No remediation is needed.

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, running on port `8090`. It is set to `enabled` state, meaning it starts automatically on boot. The unit is managed through standard systemd lifecycle commands.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued to the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks target other registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`) via SSH using the endpoints defined in `profile_infra.yaml`.

### Port Map (Fleet Context)

For reference, here is how `ai-master` fits into the broader service topology:

| Hostname | Service | Port |
|---|---|---|
| `ai-master` | `raphael-web` | `8090` |
| `agx-orin` | `qdrant` | `6333` |
| `agx-orin` | `raphael-rag` | `8002` |
| `agx-orin` | `llama-server` | `8080` |
| `maynard-Z170N-Gaming-5` | `llama-server` | `8080` |

`ai-master` does not expose inference or vector-store ports. It is purely a management and UI surface.

### Inventory Snapshot

The current inventory snapshot date is `2026-12-03T13:50:21Z`. All variable interpolations (`${INVENTORY.ai-master.*}`) resolve against this snapshot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via SSH. Playbooks are written in YAML and pushed from a control node to targets. |
| **Control plane** | The management layer of a system — the node or set of nodes responsible for orchestrating, configuring, and monitoring other nodes rather than running primary workloads. |
| **Drift** | The difference between *defined* intent (what the operator wants) and *detected* reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.homelab.local`), including both hostname and domain. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference and training workloads. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files (YAML, JSON) rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment, configuration, and lifecycle of services across multiple machines. |
| **Playbook** | An Ansible concept: a YAML file containing a list of tasks/roles to execute on target nodes. The blueprint for automated configuration. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model's response is enhanced by retrieving relevant documents from a vector database before generating an answer. |
| **SSH** | Secure Shell — a cryptographic network protocol for securely accessing and managing remote machines over an unsecured network. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Manages system startup, service lifecycle, and logging. |
| **Unit** | In systemd, a unit is a single manageable entity (service, timer, mount, etc.). `raphael-web.service` is a service unit. |
| **Vector database** | A specialized database optimized for storing and searching high-dimensional vector embeddings — used in RAG pipelines for semantic similarity search (e.g., Qdrant). |

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:38 PM EST.*
