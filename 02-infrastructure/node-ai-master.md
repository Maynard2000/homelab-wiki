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

This is the **Raphael web UI** — the operator-facing dashboard that surfaces fleet status, model availability, and infrastructure health. It is the only service declared on this node. No inference engines (llama-server, qdrant, raphael-rag) are hosted here; those run on the GPU nodes.

### State Semantics

The node's status block follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined** (`active`): Operator-authored intent — authoritative.
- **Detected** (`active`): Machine-observed reality — refreshed by discovery.
- **Future** (`active`): Planned state — excluded from drift calculations.

Because defined and detected both read `active`, drift is `none`. No reconciliation is needed.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node target the other registered fleet members (`maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`, and conditionally `agx-orin` when reachable).

The `profile_infra.yaml` file serves as the single source of truth for node intent. It uses `${INVENTORY.<node>.<key>}` interpolation to pull live values from `inventory.json`, keeping hardware specs and endpoints DRY across the fleet definition.

### Systemd Unit

The `raphael-web.service` unit is enabled at boot and currently running on port `8090`. This is the sole systemd-managed service on `ai-master`. No additional units, timers, or Docker containers are declared in the infrastructure profile.

### Network Exposure

| What | Port | Protocol |
|---|---|---|
| SSH | `${INVENTORY.ai-master.ssh_port}` | TCP |
| Raphael Web UI | `8090` | HTTP |

Port `8090` is the operator's entry point to the homelab dashboard. SSH access is used for Ansible orchestration and direct management.

### Fleet Position

`ai-master` sits at the top of the management hierarchy. It does not participate in the inference tier structure (`tier-1-fast-tactician`, `tier-2-deep-strategist`) that governs the GPU nodes. Its absence from the inference pipeline is by design — it orchestrates, it does not compute.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage remote machines over SSH. |
| **Control plane** | The management layer that directs other nodes; it makes decisions but doesn't do the heavy lifting itself. |
| **Drift** | A mismatch between what the operator *wants* (defined) and what the machine *actually is* (detected). Zero drift means everything matches. |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `ai-master.home.lan`). |
| **IaC** | Infrastructure as Code — managing servers through version-controlled config files rather than manual setup. |
| **Inventory** | A JSON file listing all nodes, their IPs, specs, and connection details. Acts as the fleet's phone book. |
| **Orchestrator** | The node or tool that coordinates configuration and deployment across multiple machines. |
| **Playbook** | A YAML file in Ansible that describes a set of tasks to execute on target nodes. |
| **Raphael** | The custom web UI and RAG (Retrieval-Augmented Generation) system built for this homelab. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM pulls in relevant documents before answering, improving accuracy. |
| **Systemd** | The init system and service manager on most modern Linux distributions; handles starting/stopping services. |
| **TLA** | Three-Letter Acronym — shorthand like "RAM" or "SSH" that stands for a longer phrase. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:40 AM EST.*
