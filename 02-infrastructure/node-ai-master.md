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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by discovery. No other services are defined, detected, or planned for this node.

### Model Workloads

`loaded_models: []` — this node hosts no LLM or inference models. It is purely an orchestration and UI host.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks target the other registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`) over SSH.

### Systemd Unit

The `raphael-web` service is managed via `raphael-web.service` under systemd (or the node's configured init system). It listens on port **8090** and is set to `enabled` at boot.

### Port Map

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (operator browser) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (Ansible control) |

### Drift Monitoring

The `profile_infra.yaml` state semantics define three layers:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

For `ai-master`, all three layers align: `defined: active`, `detected: active`, `drift: none`. The `future` list for roles and services is empty, meaning no changes are planned.

### Relationship to Other Nodes

| Node | Role | Relationship |
|---|---|---|
| `agx-orin` | edge-ai-worker | Orchestrated by `ai-master` |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Orchestrated by `ai-master` |
| `orin-nano` | registered | Orchestrated by `ai-master` |
| `pihole` | DNS | Orchestrated by `ai-master` |

`ai-master` does not participate in inference routing. It manages the fleet but delegates all model serving to GPU-equipped nodes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote machines via SSH. Playbooks are written in YAML. |
| **Control Plane** | The node responsible for managing and orchestrating other nodes, rather than running workloads itself. |
| **Drift** | The difference between defined intent (what the operator wants) and detected reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel computation, commonly for AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on text data to generate and understand language. |
| **Orchestrator** | The component or node that coordinates and automates tasks across other systems. |
| **Playbook** | An Ansible file containing a list of tasks to execute on target nodes. |
| **RAG** | Retrieval-Augmented Generation — a technique that enhances LLM responses by retrieving relevant documents from a knowledge base before generating an answer. |
| **SSH** | Secure Shell — a protocol for securely accessing and controlling remote machines over a network. |
| **Systemd** | The default init system and service manager on most modern Linux distributions. Manages services via unit files. |
| **Unit** | A systemd unit file defines how a service starts, stops, and behaves (e.g., `raphael-web.service`). |
| **Web UI** | Web User Interface — a browser-based dashboard for interacting with the system visually. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:44 PM EST.*
