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

This is the **Raphael web UI** — the operator-facing dashboard that presents homelab status, node health, and model availability. It is managed as a systemd unit (`raphael-web.service`) and is the only service running on this node.

### Loaded Models

```
loaded_models: []
```

No models are loaded on `ai-master`. This is by design — inference is delegated to GPU nodes.

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed via a dedicated systemd unit file (`raphael-web.service`). The unit is set to `enabled`, meaning it starts automatically on boot. The detected state confirms it is actively `running` on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like (defined state), what it *actually* looks like (detected state), and what is *planned* (future state).

### Drift Detection

The `state_semantics` block in `profile_infra.yaml` establishes three tiers:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

For `ai-master`, all three tiers agree: status is `active`, roles are `control-plane` and `ansible-orchestrator`, and the single service `raphael-web` is running. Drift is `none`.

### Fleet Position

`ai-master` sits at the top of the management hierarchy. It does not serve inference traffic directly. Instead, it coordinates:

- `maynard-Z170N-Gaming-5` — tier-1 fast tactician, runs `llama-server` on port `8080` with `qwen2.5-coder-7b`
- `agx-orin` — tier-2 deep strategist, runs `qdrant` (6333), `raphael-rag` (8002), and `llama-server` (8080)

The control plane issues configuration to these nodes and monitors their health through the discovery mechanism that populates the `detected` fields in `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote machines using YAML-based playbooks. |
| **Control Plane** | The management layer responsible for orchestrating, monitoring, and configuring other nodes — as opposed to doing the actual compute work. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. Zero drift means everything matches intent. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and reason about language. |
| **Orchestrator** | The component or node that coordinates and automates tasks across multiple systems. |
| **Raphael** | The custom web UI and RAG (Retrieval-Augmented Generation) system built for this homelab, providing the operator dashboard and knowledge retrieval pipeline. |
| **RAG** | Retrieval-Augmented Generation — an architecture pattern where an LLM's response is grounded by retrieving relevant documents from a vector store before generating output. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Unit** | In systemd, a unit is a file that defines a resource (service, timer, mount, etc.) and how it should be managed. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:55 PM EST.*
