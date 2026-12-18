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

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The Raphael web UI is the operator-facing dashboard served on port 8090. It is the only service defined, detected, and running on this node. No future services are planned.

### Model Workloads

`loaded_models` is an empty list. This node does not load or serve any LLM or inference model. For comparison:

| Node | Model | Port |
|---|---|---|
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | `8080` |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS` | `8080` |
| `ai-master` | *(none)* | — |

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) defines the declarative intent for every node, including `ai-master` itself.

### Systemd Unit

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with state `enabled`, meaning it starts on boot. The detected state confirms it is currently `running` on port `8090`.

### Drift Monitoring

The `profile_infra.yaml` state semantics define three dimensions:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `ai-master`, all three dimensions agree: status is `active`, roles match (`control-plane`, `ansible-orchestrator`), and the single service (`raphael-web`) is both defined and detected as running. Drift is **none**.

### Inventory Snapshot

The current inventory snapshot timestamp is `2026-12-03T13:50:21Z`. All variable interpolations (`${INVENTORY.ai-master.*}`) resolve against this snapshot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.home.local`). |
| **LLM** | Large Language Model — a neural network trained on text data to generate and reason about language. |
| **RAM** | Random Access Memory — volatile memory used by the CPU for active workloads. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, commonly used for AI inference. |
| **Drift** | The difference between defined intent (what should be) and detected reality (what is). Zero drift means perfect alignment. |
| **Systemd** | The init system and service manager for most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An agentless automation tool that uses SSH and YAML playbooks to configure and manage remote machines. |
| **Playbook** | An Ansible file containing a list of tasks or roles to execute on target hosts. |
| **Inventory** | An Ansible concept — a structured list of hosts and their connection variables (IP, SSH port, etc.). |
| **Control Plane** | The management layer responsible for orchestrating and coordinating other nodes, as opposed to running primary workloads. |
| **Orchestrator** | A system or role that automates the deployment, configuration, and lifecycle management of other systems. |
| **Unit** | In systemd, a unit file defines a single resource (service, mount, timer) that systemd can manage. |
| **RAG** | Retrieval-Augmented Generation — an architecture pattern where an LLM retrieves relevant documents from a vector store before generating a response. |
| **Schema Version** | A version tag on a configuration file indicating which structural format it follows, enabling backward-compatible evolution. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:45 AM EST.*
