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

All address fields resolve at runtime from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined or detected on this node.

### Loaded Models

None. The `loaded_models` list is empty. This is by design — `ai-master` is the orchestration brain, not an inference worker.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across all registered fleet nodes. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative intent document, with a last inventory snapshot timestamp of `2026-12-03T13:50:21Z`.

### State Semantics

The homelab uses a three-state model defined in `profile_infra.yaml`:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `ai-master`, defined and detected states are fully aligned. No drift is present.

### Systemd

The `raphael-web.service` unit is managed by the system init system (resolved dynamically via `${INVENTORY.ai-master.init}`). It is configured as `enabled`, meaning it starts on boot. The service listens on port `8090`.

### Fleet Position

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `agx-orin` | edge-ai-worker, strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | fast-tactician, inference | GTX 1080 Ti |

`ai-master` sits above the inference tier. It does not run models but coordinates the nodes that do.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool used here to configure and manage all homelab nodes from a central control machine via YAML-based playbooks. |
| **Control Plane** | The management layer of the homelab — the node responsible for orchestrating configuration, deployments, and service lifecycle across the fleet rather than running workloads itself. |
| **Drift** | A mismatch between the operator's defined intent and the machine's detected reality. `ai-master` has zero drift — its configuration matches its running state perfectly. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name that resolves to a specific machine on the network (e.g., `ai-master.home.local`). |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files (here, `profile_infra.yaml` and `inventory.json`) rather than manual configuration. |
| **Inventory** | The `inventory.json` file that stores live addresses, hardware specs, and connection details for every node. Variables like `${INVENTORY.ai-master.ip}` resolve from this file at runtime. |
| **Orchestrator** | The role of coordinating other systems — on `ai-master`, this means issuing Ansible playbooks and managing the state of all other nodes. |
| **Raphael** | The custom web UI hosted on `ai-master` (port `8090`) that serves as the operator-facing dashboard for the homelab. |
| **Systemd** | The init system and service manager used on Linux. Services like `raphael-web.service` are defined as systemd units that can be enabled to start on boot. |
| **x86_64** | The 64-bit processor architecture used by standard Intel/AMD CPUs. `ai-master` runs on this architecture, unlike `agx-orin` which uses ARM (`aarch64`). |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:58 PM EST.*
