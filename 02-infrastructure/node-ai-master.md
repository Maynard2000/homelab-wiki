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

All endpoint values resolve at runtime from the inventory source at `~/homelab-iac/inventory.json`. The node is **registered** (`registered: true`) and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in intent and confirmed `running` in detection, with zero drift.

No other services are defined, detected, or planned for this node. The `future` arrays for both services and roles are empty, indicating no scheduled additions.

### Model Workloads

`loaded_models: []` — `ai-master` hosts no LLM or inference models. This is by design. The inference nodes handle all model serving:

| Node | Model | Port |
|---|---|---|
| `agx-orin` | Qwen4-35B-A3B-UD-IQ4_XS | `8080` |
| `maynard-Z170N-Gaming-5` | qwen2.5-coder-7b | `8080` |

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and contains:

- **`profile_infra.yaml`** — the declarative state manifest defining all nodes, their roles, services, and expected drift status.
- **`inventory.json`** — the live inventory source providing IP addresses, SSH ports, FQDNs, RAM, OS, and Docker availability for every node.
- **`ARCHITECTURE.md`** — the architectural reference document.

The schema version is `1.0` and the inventory snapshot timestamp is `2026-12-03T13:50:21Z`.

### State Semantics

The homelab uses a three-state model for all node attributes:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only, refreshed by discovery |
| `future` | Planned work; excluded from drift calculations |

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is **none** across all dimensions — status, roles, and services all match.

### Systemd

The single service `raphael-web.service` runs under systemd (init system resolved from inventory). It is configured as `enabled`, meaning it starts on boot. Port `8090` is the only externally exposed port on this node.

### Network Exposure

`ai-master` exposes port `8090` for the Raphael web UI. SSH access is available on the configured `${INVENTORY.ai-master.ssh_port}`. No other ports are defined or detected.

### Drift Monitoring

The node's health is tracked across three axes:

| Axis | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | 2 roles | 2 roles | none |
| Services | 1 service | 1 service | none |

This clean drift state means the node is operating exactly as intended with no configuration divergence.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. `ai-master` is the node that runs these playbooks. |
| **Control Plane** | The management layer of a system — the component that orchestrates, configures, and monitors other nodes rather than doing direct work itself. |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual observed state). Zero drift means the system matches its blueprint. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. `ai-master` has none. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and understand language. Served on inference nodes, not on `ai-master`. |
| **Orchestrator** | A system that coordinates and automates the deployment, scaling, and management of other systems or services. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. |
| **Raphael Web UI** | The operator-facing dashboard hosted on `ai-master` at port `8090`, providing a visual interface for homelab management. |
| **SSH** | Secure Shell — a protocol for securely accessing and managing remote machines over a network. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Manages service lifecycle (start, stop, enable on boot). |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:55 AM EST.*
