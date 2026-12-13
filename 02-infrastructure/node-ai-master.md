# Compute Node: ai-master

## Purpose & Architecture

`ai-master` is the **control plane and Ansible orchestrator** for the homelab. It is a standard x86_64 machine with no GPU accelerator, serving as the central management node that drives configuration, deployment, and service lifecycle across the rest of the fleet. Its sole defined service is `raphael-web`, the web interface layer, running on port 8090.

Unlike the AI inference nodes (`agx-orin`, `maynard-Z170N-Gaming-5`), `ai-master` carries no model workloads. Its `loaded_models` list is empty. This is intentional: the node's role is orchestration, not computation. It issues playbooks, manages inventory state, and hosts the Raphael web UI that provides the operator-facing dashboard.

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

Hardware model, RAM, OS, init system, and Docker availability are resolved dynamically from `inventory.json` via variable interpolation in `profile_infra.yaml`. The node has no dedicated GPU — all inference work is offloaded to `agx-orin` (Jetson AGX Orin) and `maynard-Z170N-Gaming-5` (GTX 1080 Ti).

### Service: raphael-web

The single service on this node:

| Property | Value |
|---|---|
| Name | `raphael-web` |
| Port | `8090` |
| Unit | `raphael-web.service` |
| State | enabled (defined) / running (detected) |

This is the operator-facing web dashboard for the Raphael homelab system. It is the only service running on `ai-master`, consistent with the node's orchestration-only role.

### Endpoint

| Field | Value |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All endpoint values resolve from `inventory.json` at runtime. The node is registered (`registered: true`) and reachable via SSH for Ansible playbook execution.

## Deployment & Wiring

### Systemd Unit

The service is managed as a systemd unit:

- **Unit name:** `raphael-web.service`
- **State:** `enabled` — starts automatically on boot
- **Detected state:** `running` — confirmed active by discovery

No future services are planned for this node (`future: []`).

### Ansible Orchestration Role

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with the inventory source at `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file defines the desired state for all nodes, and `ai-master` is the node that applies it.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| SSH | ansible access | TCP |

Port 8090 is the only application-facing port. SSH access is used for Ansible orchestration and remote management.

### Drift Monitoring

The node's drift status is `none` across all three dimensions:

- **Status:** defined `active`, detected `active`
- **Roles:** defined and detected both list `control-plane` and `ansible-orchestrator`
- **Services:** defined `raphael-web` on port 8090, detected `raphael-web` running on port 8090

No configuration drift exists. The node is in a clean, converged state.

### Relationship to Other Nodes

`ai-master` does not run inference workloads but depends on the inference nodes for the Raphael system to function end-to-end:

| Node | Role | Key Service |
|---|---|---|
| `ai-master` | control-plane | `raphael-web` (`:8090`) |
| `agx-orin` | edge-ai-worker | `llama-server` (`:8080`) |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | `llama-server` (`:8080`) |

The web UI on `ai-master` likely proxies or references the inference endpoints on the other nodes, but no direct service dependency is declared in `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing systems. Playbooks written in YAML are executed from a control node to provision and maintain remote machines. |
| **Control plane** | The management layer of a system — the node or set of nodes responsible for orchestrating, monitoring, and directing other nodes rather than performing primary workloads. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. Zero drift means the system matches its declared configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.homelab.local`), used for DNS resolution and SSH targeting. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI/ML inference workloads. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files (like YAML) rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment, configuration, and lifecycle management of other systems. |
| **Playbook** | An Ansible file (YAML format) that defines a set of tasks to be executed on target nodes — the fundamental unit of Ansible automation. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where a language model's responses are augmented with retrieved context from a knowledge base (e.g., vector databases like Qdrant). |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Services are defined as `.service` unit files and managed via `systemctl`. |
| **x86_64** | A 64-bit CPU architecture (also called amd64) used by most Intel and AMD desktop/server processors. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:23 AM EST.*
