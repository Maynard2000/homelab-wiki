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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. No other services are defined, detected, or planned for this node.

### Loaded Models

None. The `loaded_models` array is empty. This is by design — `ai-master` is an orchestration node, not an inference node.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the **Ansible orchestrator** for the entire fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration management across all registered nodes.

The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative state manifest. It uses a three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is **none** — intent and reality are in sync.

### Service Management

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`). It is set to `enabled` (starts on boot) and confirmed `running` on port `8090`. The init system is resolved dynamically from inventory (`${INVENTORY.ai-master.init}`).

### Fleet Position

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `agx-orin` | edge-ai-worker | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | GTX 1080 Ti |

`ai-master` sits above the inference tier. It does not run models, does not serve inference endpoints, and does not host vector databases. Its job is to keep everything else configured correctly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage remote machines over SSH. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.lan`). |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means the system matches its specification. |
| **Control plane** | The management layer that orchestrates, configures, and monitors other nodes — as opposed to the data plane, which handles actual workloads. |
| **Systemd unit** | A service definition file used by the systemd init system to manage how a program starts, stops, and restarts. |
| **GPU / nvgpu** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference. NVIDIA GPUs use the `nvgpu` kernel driver. |
| **Inference node** | A machine dedicated to running AI model inference (generating outputs from trained models), as opposed to training or orchestration. |
| **Inventory** | In Ansible, a structured list of managed hosts and their connection details. Here, `inventory.json` is the single source of truth for IPs, ports, and hardware specs. |
| **Schema version** | A version tag on `profile_infra.yaml` ensuring the file structure matches the expected format for tooling and validation. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:39 PM EST.*
