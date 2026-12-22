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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable over SSH on its configured port for Ansible playbook execution.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard — the UI through which the homelab owner interacts with the fleet. It is defined as `enabled` (systemd intent) and detected as `running` (observed reality), confirming zero drift on this service.

No other services are defined, detected, or planned for this node. Its `future` arrays for both services and roles are empty.

### Status & Drift

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Overall status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web :8090 | raphael-web :8090 | none |
| Loaded models | (empty) | (empty) | none |

Drift is calculated by comparing the `defined` block (operator-authored intent) against the `detected` block (machine-observed reality). The `future` block is excluded from drift calculations per the state semantics in `profile_infra.yaml`.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks target the other registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`) over SSH using their configured endpoints.

### Systemd Unit

The `raphael-web` service is managed via `raphael-web.service`, a systemd unit file. It is set to `enabled` state, meaning it starts automatically on boot. The service listens on port `8090`.

### Network Wiring

| From | To | Port | Purpose |
|---|---|---|---|
| Operator browser | `ai-master` | `8090` | Raphael web UI |
| `ai-master` | all nodes | `${ssh_port}` | Ansible SSH |

The node does not expose inference endpoints. No model-serving ports (e.g., `8080` for llama-server) are bound on `ai-master`.

### Inventory Snapshot

The current inventory snapshot timestamp is `2026-12-03T13:50:21Z`. All variable interpolations (`${INVENTORY.ai-master.*}`) resolve against this snapshot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control plane** | The management layer of a system — the part that makes decisions and issues commands, as opposed to the data/compute plane that does the heavy lifting. |
| **Drift** | The difference between what the operator *intends* (defined) and what the machine *actually is* (detected). Zero drift means intent and reality match. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, e.g., `ai-master.homelab.local`. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, commonly used for AI inference and rendering. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and configuration of other systems. |
| **RAM** | Random Access Memory — the working memory of a computer; determines how much data it can hold in active use. |
| **Raphael** | The custom web UI and RAG system built for this homelab, providing the operator dashboard and retrieval-augmented generation capabilities. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model's response is enhanced by fetching relevant documents from a knowledge base before generating an answer. |
| **SSH** | Secure Shell — a protocol for securely accessing and executing commands on a remote machine over a network. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages how services start, stop, and restart. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs, as opposed to ARM-based architectures like aarch64. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:01 AM EST.*
