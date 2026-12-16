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

The Raphael web UI is the operator-facing dashboard served on port **8090**. It is the only service on this node — no inference servers, no vector databases, no RAG endpoints. Those live on the worker nodes:

- **`agx-orin`** hosts `qdrant` (6333), `raphael-rag` (8002), and `llama-server` (8080)
- **`maynard-Z170N-Gaming-5`** hosts `llama-server` (8080) running `qwen2.5-coder-7b`

### State Semantics

The node's status block follows the homelab's three-state model defined in `profile_infra.yaml`:

| State | Value | Meaning |
|---|---|---|
| `defined` | `active` | Operator-authored intent |
| `detected` | `active` | Machine-observed reality |
| `future` | `active` | Planned state |
| `drift` | `none` | No divergence |

Because `defined` matches `detected` with no drift, `ai-master` is fully converged. No remediation playbooks are needed.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac` with the inventory source at `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across the entire fleet — it is the single point from which all infrastructure changes are issued.

The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative state document. It defines what each node *should* look like (defined), records what discovery finds (detected), and tracks planned changes (future). Drift is calculated by comparing `defined` against `detected` — `future` items are excluded from drift calculations.

### Port Map

| Port | Service | Node |
|---|---|---|
| `8090` | `raphael-web` | `ai-master` |
| `8080` | `llama-server` | `maynard-Z170N-Gaming-5` |
| `6333` | `qdrant` | `agx-orin` |
| `8002` | `raphael-rag` | `agx-orin` |

### Systemd Units

The node runs `raphael-web.service` as a systemd-managed unit in `enabled` state, ensuring it starts on boot. No other systemd units are defined for this node in the infrastructure profile.

### Inventory Snapshot

The current inventory snapshot timestamp is `2026-12-03T13:50:21Z`. All variable interpolations (`${INVENTORY.ai-master.*}`) resolve against this snapshot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`) |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM pulls in relevant documents before answering |
| **Drift** | The gap between what is *defined* (intended config) and what is *detected* (actual running state) |
| **Defined** | Operator-authored intent in `profile_infra.yaml`; the authoritative desired state |
| **Detected** | Machine-observed reality; read-only, refreshed by automated discovery |
| **Future** | Planned work; excluded from drift calculations until deployed |
| **Control plane** | The node responsible for orchestrating and managing other nodes, not running workloads itself |
| **Ansible orchestrator** | The machine that runs Ansible playbooks to configure and deploy across the fleet |
| **Systemd** | The init system and service manager on Linux; manages how services start, stop, and restart |
| **GPU / nvgpu** | Graphics Processing Unit — a hardware accelerator used for AI inference workloads |
| **LLM** | Large Language Model — the AI model class served by `llama-server` on inference nodes |
| **Vector DB** | A database optimized for storing and searching high-dimensional embeddings (e.g., Qdrant) |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:01 AM EST.*
