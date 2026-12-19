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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and detected as `running`, confirming zero drift on the service layer. No other services (no inference engines, no vector databases) are deployed on this node.

### Loaded Models

```
loaded_models: []
```

Explicitly empty. This node does not host any LLM or inference model. Model workloads are distributed to:

- **`agx-orin`** — `Qwen4-35B-A3B-UD-IQ4_XS` (currently unreachable, drift present)
- **`maynard-Z170N-Gaming-5`** — `qwen2.5-coder-7b` (active, drift none)

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are executed against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a last snapshot timestamp of `2026-12-03T13:50:21Z`.

### State Semantics

The homelab uses a three-state model defined in `profile_infra.yaml`:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

Drift is calculated by comparing `defined` against `detected`. For `ai-master`, all three dimensions (status, roles, services) show **drift: none** — the node is exactly where the operator intends it to be.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP (web UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | management access |

Port `8090` is the only application-level port. SSH access uses the port defined in inventory. No inference ports (`8080`, `6333`, `8002`) are present on this node — those belong to the GPU nodes.

### Systemd Unit

The single service unit is `raphael-web.service`, managed by the system's init system (resolved dynamically from inventory). The unit is set to `enabled`, meaning it starts on boot. Detection confirms it is currently `running`.

### Relationship to Other Nodes

`ai-master` does not directly serve content to end-users beyond the Raphael dashboard. Its orchestration role means it SSHes into other nodes to push configuration. The fleet topology is:

| Node | Role | GPU |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`) |
| **SSH** | Secure Shell — encrypted remote terminal protocol used for node management |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel compute, used here for AI inference |
| **LLM** | Large Language Model — AI models trained on text data for generation tasks |
| **Drift** | Mismatch between defined intent (`defined`) and observed reality (`detected`) |
| **Ansible** | Automation tool that pushes configuration to remote nodes over SSH using YAML playbooks |
| **systemd** | Linux init system responsible for starting and managing services (units) |
| **Unit** | A systemd service definition file (`.service`) that controls how a program starts/stops |
| **Orchestrator** | The node that coordinates and automates tasks across other machines |
| **Control plane** | The management layer that directs other nodes without running primary workloads itself |
| **RAG** | Retrieval-Augmented Generation — technique combining a vector database with an LLM for grounded answers |
| **Vector DB** | Database optimized for storing and searching high-dimensional embeddings (e.g., Qdrant) |
| **x86_64** | 64-bit processor architecture standard for Intel/AMD desktop and server CPUs |
| **aarch64** | 64-bit ARM processor architecture used by NVIDIA Jetson and similar embedded boards |
| **nvgpu** | NVIDIA GPU kernel driver interface used on Jetson (ARM-based) platforms |
| **inventory.json** | The machine-readable file listing all nodes, their IPs, specs, and credentials |
| **profile_infra.yaml** | The authoritative state manifest describing every node's roles, services, and drift status |
| **Schema version** | Version tag (`1.0`) indicating the structure/format of `profile_infra.yaml` |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:50 AM EST.*
