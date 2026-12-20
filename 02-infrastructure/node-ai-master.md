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

The endpoint block is resolved at render time from the canonical `inventory.json` snapshot (`2026-12-03T13:50:21Z`). SSH access is the primary remote-management channel used by Ansible playbooks originating from this node itself (self-referential orchestration) and by the operator's workstation.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard — a web UI that surfaces fleet status, drift reports, and node health. It is the only service on this node; no inference engines, vector databases, or RAG backends are hosted here.

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined** (`active`): operator-authored intent — authoritative.
- **Detected** (`active`): machine-observed reality — refreshed by discovery.
- **Future** (`active`): planned state — excluded from drift calculations.

Because defined and detected both read `active`, drift is **none**. No remediation playbooks are required.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the canonical inventory source is `~/homelab-iac/inventory.json`. All node profiles, service definitions, and drift calculations are driven from this repository.

The `profile_infra.yaml` file serves as the single source of truth for node intent. It declares:

- **Roles** (defined, detected, future) per node.
- **Services** (name, port, unit, state) per node.
- **Status** (defined, detected, future, drift) per node.
- **Loaded models** per node (empty for `ai-master`).

### systemd Units

The `raphael-web.service` unit is managed by the node's init system (resolved dynamically via `${INVENTORY.ai-master.init}`). The unit is set to `enabled`, meaning it starts on boot. The detected state confirms it is currently `running` on port `8090`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the sole application-facing port. SSH is the management channel. No other ports are defined or detected.

### Fleet Position

`ai-master` sits at the top of the orchestration hierarchy. It does not participate in inference routing, model serving, or vector storage. Those responsibilities belong to:

- `agx-orin` — tier-2 deep strategist, edge AI worker (Qdrant, Raphael-RAG, llama-server).
- `maynard-Z170N-Gaming-5` — tier-1 fast tactician, bare-metal inference (llama-server with `qwen2.5-coder-7b`).

`ai-master` consumes no models and exposes no inference endpoints. Its value is purely operational: it is the node that keeps every other node configured correctly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control plane** | The management layer of a system — the part that decides *what* should run and *where*, as opposed to the data/compute layer that actually does the work. |
| **Drift** | A mismatch between the operator's declared intent (`defined`) and what the machine is actually doing (`detected`). Drift signals that something has changed without authorization. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.homelab.local`). |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The first process started at boot that manages all other services (e.g., `systemd`, `sysvinit`). |
| **Orchestrator** | A node or tool that coordinates and automates tasks across multiple machines — in this case, Ansible running from `ai-master`. |
| **Playbook** | A YAML file in Ansible that defines a set of tasks to execute on target nodes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model's responses are grounded in retrieved documents from a vector database. |
| **systemd** | The most common init system and service manager on modern Linux distributions. Units are `.service` files managed by `systemctl`. |
| **Unit** | A systemd resource — typically a `.service` file that defines how a program is started, stopped, and monitored. |
| **Vector database** | A specialized database optimized for storing and searching high-dimensional embeddings (e.g., Qdrant), used in RAG pipelines. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:24 PM EST.*
