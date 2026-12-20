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

All endpoint values resolve at runtime from `inventory.json`. The node is **registered** (`registered: true`), meaning discovery agents can reach it and report state back to the IaC pipeline.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined, detected, or planned for this node.

### Model Workloads

`loaded_models: []` — this node hosts zero inference models. It is purely an orchestration and UI host.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks target the other registered nodes in the fleet, pushing configuration and service definitions defined in `profile_infra.yaml`.

The `profile_infra.yaml` file uses a three-state model for every node:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is **none** across all dimensions.

### Systemd Unit

The `raphael-web.service` unit is managed by the node's init system (resolved dynamically via `${INVENTORY.ai-master.init}`). It is set to `enabled`, ensuring it starts on boot. The service listens on port **8090**.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

### Fleet Position

`ai-master` sits at the top of the homelab hierarchy as the management brain. It does not participate in inference routing or model serving. The GPU nodes (`agx-orin` with Orin nvgpu, `maynard-Z170N-Gaming-5` with GTX 1080 Ti) handle all LLM and AI workloads. `ai-master` ensures they stay configured correctly and provides the web interface through which the operator monitors and controls the fleet.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.lan`) |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference |
| **LLM** | Large Language Model — an AI model trained on text, used for generation and reasoning tasks |
| **Drift** | The difference between what is *defined* (intended config) and what is *detected* (actual running state) |
| **Playbook** | An Ansible file containing a list of tasks to automate configuration on remote nodes |
| **Inventory** | A JSON/YAML file listing all managed nodes, their addresses, and hardware specs |
| **Systemd** | The init system and service manager used on most modern Linux distributions |
| **Orchestrator** | A node or tool that coordinates and automates actions across multiple machines |
| **Control Plane** | The management layer responsible for directing other nodes, as opposed to doing raw computation |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents before answering |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:37 AM EST.*
