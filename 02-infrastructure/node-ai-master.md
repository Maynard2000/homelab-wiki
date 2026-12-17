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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service running on this node. No inference engines, vector databases, or RAG services are hosted here; those live on `agx-orin` (ports `6333`, `8002`, `8080`) and `maynard-Z170N-Gaming-5` (port `8080`).

### State Semantics

The node's status block follows the homelab's three-state model:

| State | Value | Meaning |
|---|---|---|
| `defined` | `active` | Operator-authored intent |
| `detected` | `active` | Machine-observed reality |
| `future` | `active` | Planned state |
| `drift` | `none` | No divergence |

Because `defined` and `detected` are in agreement, no remediation playbooks are needed. The `loaded_models` list is empty, confirming this node does not serve any LLM or vision model.

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is `raphael-web.service`, bound to port `8090`. It is set to `enabled` (starts on boot) and confirmed `running` by discovery. No other systemd units are declared in `profile_infra.yaml` for this node.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with an inventory snapshot timestamped `2026-12-03T13:50:21Z`.

### Port Map (Fleet Context)

For reference, here is how `ai-master` fits into the broader port landscape:

| Hostname | Service | Port |
|---|---|---|
| `ai-master` | `raphael-web` | `8090` |
| `agx-orin` | `qdrant` | `6333` |
| `agx-orin` | `raphael-rag` | `8002` |
| `agx-orin` | `llama-server` | `8080` |
| `maynard-Z170N-Gaming-5` | `llama-server` | `8080` |

`ai-master` does not share ports with inference nodes — its `8090` is unique in the fleet.

### Drift & Remediation

With `drift: none` and no future roles or services planned, `ai-master` requires no active remediation. It is a stable, single-purpose management node. Any changes to its configuration should be authored in `profile_infra.yaml` and propagated via Ansible playbooks from this node to the rest of the fleet.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **LLM** | Large Language Model — a neural network trained on text that can generate, summarize, and reason about language. |
| **RAM** | Random Access Memory — volatile memory used by the CPU for active workloads. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given access to external documents (via a vector database) to improve factual accuracy. |
| **SSH** | Secure Shell — the encrypted protocol used for remote terminal access to the node. |
| **systemd** | The init system and service manager on most modern Linux distributions; controls which services start at boot and how they are monitored. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of exactly three letters (e.g., RAM, SSH, IaC). |
| **UI** | User Interface — the visual dashboard or screen through which an operator interacts with a system. |
| **x86_64** | The 64-bit instruction set architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:28 AM EST.*
