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

All endpoint values resolve at runtime from `inventory.json`. The node is fully registered in the inventory and reachable by the Ansible orchestrator.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, consistent with the node's orchestration-only role. No inference engines, vector databases, or RAG services are hosted here; those live on `agx-orin` (Qdrant on `6333`, Raphael-RAG on `8002`, llama-server on `8080`) and `maynard-Z170N-Gaming-5` (llama-server on `8080`).

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not run any LLM or inference workloads.

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts on boot. The detected state confirms it is currently `running` on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) defines the desired state for every node in the fleet, using a three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

`ai-master` itself has zero drift: defined, detected, and future states all align at `active` with both roles and the single service matching across all three dimensions.

### Network Exposure

Port `8090` is the sole externally-facing port on `ai-master`. This serves the Raphael web dashboard. No other ports are defined or detected. SSH access is available on the configured `ssh_port` from `inventory.json`.

### Drift Monitoring

The node's drift status is `none`. This means the discovery process has confirmed that:

- Both defined roles (`control-plane`, `ansible-orchestrator`) are detected as active.
- The defined service (`raphael-web` on `8090`) is detected as running.
- No future roles or services are planned.
- Overall status is `active` across defined, detected, and future states.

This clean drift state makes `ai-master` a reliable anchor for the fleet — when the control plane is healthy and in sync, the operator can trust that playbook runs and inventory queries will reflect reality.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|---|---|---|
| `agx-orin` | edge-ai-worker | Orchestrated by ai-master |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Orchestrated by ai-master |
| `orin-nano` | registered | Orchestrated by ai-master |
| `pihole` | registered | Orchestrated by ai-master |

All other nodes are managed through Ansible playbooks issued from `ai-master`. The control plane does not participate in inference, storage, or DNS workloads — it is purely the command center.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control Plane** | The node responsible for managing, configuring, and orchestrating other nodes — as opposed to running workloads itself. |
| **Drift** | A mismatch between the operator-defined desired state and the machine-detected actual state. `none` means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. `ai-master` has none. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on text data to generate, summarize, or reason about language. |
| **Orchestrator** | The component or node that coordinates and automates tasks across multiple machines. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAM** | Random Access Memory — the system's working memory, measured here in gigabytes (`ram_gb`). |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with a vector database to ground responses in external knowledge. |
| **SSH** | Secure Shell — the protocol used for encrypted remote access to a machine, typically on a dedicated port. |
| **Systemd** | The init system and service manager for most modern Linux distributions; manages daemons via unit files. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from the initial letters of a phrase (e.g., RAM, GPU). |
| **Unit** | A systemd unit file that defines how a service starts, stops, and behaves (e.g., `raphael-web.service`). |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:31 PM EST.*
