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

[Drift](/glossary#drift) status is **none** — defined intent matches detected reality across all dimensions (status, roles, services).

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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable over SSH for Ansible playbook execution and serves the Raphael web UI on a dedicated port.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the operator-facing dashboard — the primary UI through which the homelab owner interacts with the fleet. The service is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by discovery, contributing to the clean drift status.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design — `ai-master` is an orchestration node, not an inference node.

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is managed via systemd:

- **Unit**: `raphael-web.service`
- **Port**: `8090`
- **State**: `enabled` (starts on boot), confirmed `running` by discovery

No other systemd units are declared in the node's profile. The node's init system is resolved dynamically from inventory (`${INVENTORY.ai-master.init}`), but the service management pattern follows standard systemd conventions.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks and profiles (including `profile_infra.yaml`) are authored and maintained on this node, then pushed to targets.

Key orchestration artifacts:

- **`profile_infra.yaml`** — declares all node roles, services, hardware specs, and drift status. This is the authoritative intent file.
- **`inventory.json`** — provides runtime-resolvable variables (IPs, RAM, OS, SSH ports) referenced via `${INVENTORY.*}` interpolation.
- **`ARCHITECTURE.md`** — documents the overall homelab architecture and node relationships.

### Network Wiring

`ai-master` exposes port `8090` for the Raphael web UI. SSH access uses the port defined in `${INVENTORY.ai-master.ssh_port}`. No other ports are declared in the node profile. As the control plane, it initiates outbound SSH connections to all other registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`) for configuration management and discovery.

### Drift & State Semantics

The node's state is tracked across three dimensions per the `profile_infra.yaml` schema:

- **Defined**: operator-authored intent (authoritative)
- **Detected**: machine-observed reality (read-only, refreshed by discovery)
- **Future**: planned work (excluded from drift calculations)

All three dimensions report `active` status, and drift is `none`. The `future` roles and services lists are empty — no planned additions are recorded for this node.

### Relationship to Other Nodes

| Node | Role | Relationship |
|---|---|---|
| `agx-orin` | edge-ai-worker | Managed by ai-master |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Managed by ai-master |
| `orin-nano` | (registered) | Managed by ai-master |
| `pihole` | (registered) | Managed by ai-master |

`ai-master` does not participate in inference, RAG, or vector storage workloads. Those are handled by `agx-orin` (Qdrant, Raphael-RAG, llama-server) and `maynard-Z170N-Gaming-5` (llama-server with qwen2.5-coder-7b).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. |
| **Control plane** | The node responsible for orchestrating, configuring, and managing other nodes — as opposed to running workloads. |
| **Drift** | The difference between defined intent (what the operator wants) and detected reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel computation, commonly for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | The component or node that coordinates and automates tasks across multiple systems. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a model retrieves relevant documents before generating a response, improving accuracy. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager used on most modern Linux distributions; manages how services start, stop, and restart. |
| **UI** | User Interface — the visual dashboard or screen through which a human interacts with a system. |
| **Unit** | In systemd, a `.service` unit file defines how a particular process or service is started and managed. |
| **Variable interpolation** | Substituting placeholder values (like `${INVENTORY.ai-master.ip}`) with real values from a data source at runtime. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:03 AM EST.*
