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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. No future services are planned.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design — `ai-master` is not an inference node.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across all registered fleet nodes. The `profile_infra.yaml` file serves as the declarative state manifest — it defines intent (`defined`), records observed reality (`detected`), and tracks planned work (`future`). Drift is calculated by comparing `defined` against `detected`; `future` entries are excluded from drift calculations.

### Systemd

The sole service unit is `raphael-web.service`, bound to port `8090`. It is enabled at boot and confirmed running. No other systemd units are managed on this node per the current profile.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

### Drift Status

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 | none |

Zero drift across all dimensions. The node is fully converged.

### Relationship to Other Nodes

`ai-master` does not run inference. For comparison:

| Node | Accelerator | Role | Models |
|---|---|---|---|
| `ai-master` | none | control-plane | none |
| `maynard-Z170N-Gaming-5` | GTX 1080 Ti | tier-1-fast-tactician | qwen2.5-coder-7b |
| `agx-orin` | Orin (nvgpu) | tier-2-deep-strategist | Qwen4-35B-A3B |

`ai-master` orchestrates the fleet but delegates all GPU workloads to the nodes above.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuration management and application deployment. Uses YAML-based playbooks to provision and manage remote machines over SSH. |
| **Control plane** | The management layer responsible for orchestrating, configuring, and monitoring other nodes. It does not run workloads itself. |
| **Drift** | The difference between *defined* intent (what the operator wants) and *detected* reality (what the machine actually reports). Zero drift means full convergence. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.local`), including both hostname and domain. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference and training workloads. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Inventory** | In Ansible, the structured list of managed nodes (hosts), their addresses, credentials, and group memberships. Here, stored as `inventory.json`. |
| **Orchestrator** | A system or role that coordinates and automates the deployment, scaling, and management of services across multiple nodes. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. Written in YAML. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with an external knowledge retrieval system (like a vector database) to ground responses in factual data. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Manages system services via unit files (e.g., `raphael-web.service`). |
| **x86_64** | A 64-bit CPU architecture standard for Intel and AMD processors. The most common architecture for desktops, servers, and homelab machines. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:34 AM EST.*
