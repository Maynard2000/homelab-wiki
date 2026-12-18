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
| Registered | `true` |

All endpoint values resolve at runtime from `inventory.json`. The node is reachable and confirmed active by discovery.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by detection. No future services are planned for this node.

### Loaded Models

None. The `loaded_models` array is empty. This is by design — `ai-master` is the orchestration brain, not an inference worker.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) defines the desired state for every node, including `ai-master` itself.

The state semantics follow a three-layer model:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `ai-master`, defined and detected states are fully aligned across all three layers (status, roles, services), yielding **zero drift**.

### Systemd

The `raphael-web.service` unit is managed by the system init system (resolved dynamically from `${INVENTORY.ai-master.init}`). It is configured as `enabled`, meaning it starts on boot, and is currently confirmed `running` on port `8090`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP (web UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | management access |

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | `control-plane`, `ansible-orchestrator` | `control-plane`, `ansible-orchestrator` | none |
| Services | `raphael-web` | `raphael-web` | none |

No drift is present. The node is healthy and fully aligned with its declared intent.

### Relationship to Other Nodes

`ai-master` does not run inference. It orchestrates:

- **`agx-orin`** — Jetson AGX Orin, aarch64, runs `qdrant` (6333), `raphael-rag` (8002), `llama-server` (8080). Currently **unreachable** with drift present.
- **`maynard-Z170N-Gaming-5`** — x86_64 with GTX 1080 Ti, runs `llama-server` (8080) with `qwen2.5-coder-7b`. Active, no drift.
- **`pihole`** — DNS management node, also registered and managed from this control plane.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative config files rather than manual setup |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific machine (e.g., `ai-master.home.lan`) |
| **Drift** | The gap between what is *defined* (intended state) and what is *detected* (actual state); zero drift means perfect alignment |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference |
| **RAM** | Random Access Memory — the working memory of a computer |
| **HTTP** | HyperText Transfer Protocol — the protocol used by web browsers and web UIs |
| **Systemd** | The default init system and service manager on most modern Linux distributions |
| **Ansible** | An automation tool for configuring and managing groups of servers using YAML-based playbooks |
| **Control plane** | The management layer that oversees and coordinates other systems, as opposed to doing the actual work |
| **Orchestrator** | A system or node that automates the deployment, coordination, and lifecycle of other services or machines |
| **Inference** | Running a trained AI model to produce outputs (e.g., text generation), as opposed to training the model |
| **Playbook** | An Ansible file containing a list of tasks/commands to execute on target nodes |
| **Inventory** | A structured record (typically JSON) of all known machines, their addresses, and their properties |
| **Raphael** | The custom web UI and RAG system built for this homelab, serving as the operator dashboard |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, improving accuracy |
| **Schema version** | A version tag on a config file that ensures parsers and tools expect the correct structure |

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:41 AM EST.*
