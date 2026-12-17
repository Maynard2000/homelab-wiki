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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service declared on this node, reinforcing its role as a lightweight management endpoint rather than a workload host.

### Model Workloads

`loaded_models: []` — no models are loaded or served from this node. This is by design. Inference is delegated to:

- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` via `llama-server` on port `8080`
- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` via `llama-server` on port `8080`

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across all registered fleet nodes. The `profile_infra.yaml` file serves as the single source of truth for node intent — defining roles, services, hardware specs, and expected state for every machine.

### State Semantics

The homelab uses a three-state model defined in `profile_infra.yaml`:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

Drift is calculated by comparing `defined` against `detected`. For `ai-master`, drift is **none** — the node is exactly where the operator intends it to be.

### systemd Units

The node runs `raphael-web.service` as a systemd unit in the `enabled` state, ensuring it starts on boot. The init system is resolved dynamically from inventory (`${INVENTORY.ai-master.init}`), consistent with a standard Linux systemd setup.

### Network Exposure

Only port `8090` is exposed for the Raphael web UI. No inference ports (`8080`), vector DB ports (`6333`), or RAG API ports (`8002`) are bound on this node — those are exclusive to the inference workers.

### Inventory Snapshot

The current inventory snapshot is dated `2026-12-03T13:50:21Z`. The node is registered and active in both defined and detected state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. It requires no agent on target machines — it communicates over SSH. |
| **Control Plane** | The management layer of a system. In this homelab, `ai-master` is the control plane — it decides what runs where but doesn't run the heavy workloads itself. |
| **Drift** | The difference between what you *intended* a system to look like (`defined`) and what it *actually* looks like (`detected`). Zero drift means everything matches. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a machine (e.g., `ai-master.home.local`), including both hostname and domain. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, commonly used for AI inference. `ai-master` has none; other nodes do. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files (like YAML) rather than manual configuration. |
| **Inventory** | In Ansible, a structured list of all managed nodes with their connection details, variables, and groupings. Here it lives in `inventory.json`. |
| **Orchestrator** | A system or role that coordinates and automates the deployment and lifecycle of services across multiple machines. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where a language model's responses are enhanced by fetching relevant documents from a vector database before generating an answer. |
| **systemd** | The default init system and service manager on most modern Linux distributions. It manages how services start, stop, and restart. |
| **Unit** | In systemd, a unit is a single service or task definition (e.g., `raphael-web.service`). Units are controlled via `systemctl`. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/laptop CPUs, as opposed to ARM-based architectures like those in NVIDIA Jetson boards. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:48 PM EST.*
