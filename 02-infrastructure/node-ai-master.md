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

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service running on this node. No inference engines, vector databases, or RAG services are hosted here; those live on `agx-orin` and `maynard-Z170N-Gaming-5`.

### Loaded Models

**None.** The `loaded_models` list is empty. This is by design — `ai-master` is not an inference node.

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is `raphael-web.service`, bound to port **8090**. It is declared `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No drift exists between intent and reality.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with the inventory source at `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like (defined), what it *actually* looks like (detected), and what is *planned* (future). Drift is computed by comparing defined vs. detected; future entries are excluded from drift calculations.

### Network Exposure

Only port **8090** (Raphael web UI) is exposed. SSH access uses the port defined in `${INVENTORY.ai-master.ssh_port}`. No other ports are declared or detected.

### Drift Status

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web :8090 | raphael-web :8090 (running) | none |

The node is fully converged. No remediation playbooks are needed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a vector store before generating a response, improving factual accuracy. |
| **Drift** | The difference between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). Zero drift means full convergence. |
| **Defined / Detected / Future** | Three-state model used in `profile_infra.yaml`: **defined** is operator-authored intent (authoritative), **detected** is machine-observed reality (read-only, refreshed by discovery), **future** is planned work (excluded from drift calculations). |
| **Control Plane** | The management layer of a system — responsible for orchestration, configuration, and lifecycle decisions rather than direct workload execution. |
| **Ansible Orchestrator** | The node that runs Ansible playbooks to configure and manage other nodes in the fleet. |
| **Systemd** | The init system and service manager for Linux; `.service` units define how daemons start, stop, and restart. |
| **GPU / Accelerator** | A specialized processor (e.g., NVIDIA GTX 1080 Ti, Jetson Orin nvgpu) optimized for parallel workloads like AI inference. `ai-master` has none. |
| **Variable Interpolation** | Substituting `${INVENTORY.node.field}` placeholders in YAML with real values from `inventory.json` at parse time, keeping secrets and addresses out of committed files. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:01 PM EST.*
