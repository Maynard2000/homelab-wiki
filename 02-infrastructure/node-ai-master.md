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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service running on this node. No inference engines, vector databases, or RAG services are hosted here; those live on `agx-orin` and `maynard-Z170N-Gaming-5`.

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined** (`active`): Operator-authored intent — authoritative.
- **Detected** (`active`): Machine-observed reality — refreshed by discovery.
- **Future** (`active`): Planned state — excluded from drift calculations.

Drift is **none**, meaning the node is operating exactly as intended.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node push configuration to all registered fleet members. The `profile_infra.yaml` file serves as the declarative intent document — it defines what each node should look like, and discovery agents compare that against detected reality to surface drift.

### Systemd Unit

The sole service on `ai-master` is:

- **Unit**: `raphael-web.service`
- **Port**: `8090`
- **State**: `enabled` (starts on boot) and confirmed `running`

No additional systemd units, Docker containers, or cron jobs are defined for this node in the current profile.

### Fleet Position

`ai-master` sits at the top of the management hierarchy. It does not participate in inference routing or model serving. Its network exposure is minimal — port `8090` for the web dashboard and standard SSH for Ansible operations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via SSH. Playbooks written in YAML describe desired state. |
| **Control plane** | The node responsible for orchestrating and managing other nodes, rather than running workloads itself. |
| **Drift** | The difference between defined intent (what should be) and detected reality (what is). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files rather than manual setup. |
| **Inventory** | The structured record (`inventory.json`) of all known nodes, their endpoints, and hardware specs. |
| **Orchestrator** | The role that coordinates deployment and configuration across multiple machines. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents before generating a response. |
| **Systemd** | The init system and service manager on most modern Linux distributions. Units define how services start, stop, and restart. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:41 PM EST.*
