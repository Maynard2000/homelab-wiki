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

The Raphael web UI is the operator-facing dashboard served on port **8090**. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state — no drift.

No other services are defined, detected, or planned for this node. Its `future` lists for both roles and services are empty, indicating no scheduled expansions.

### Model Workloads

`loaded_models: []` — this node hosts zero inference models. All LLM and embedding workloads are delegated:

- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port 8080 (GTX 1080 Ti)
- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port 8080 (Jetson AGX Orin)

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |
| `8090` | raphael-web | HTTP |

Only two ports are in use. No inference ports (8080, 6333, 8002) are bound on this node — those belong to the GPU nodes.

### Systemd Units

The single managed unit is `raphael-web.service`, configured as `enabled` (starts on boot). No other systemd units are declared in the infrastructure profile for this node.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | 2 | 2 | none |
| Services | 1 | 1 | none |

The node is fully converged. No remediation playbooks are needed.

### Playbook Targets

As the orchestrator, `ai-master` targets other nodes. Current fleet targets include `maynard-Z170N-Gaming-5` (registered, active) and `orin-nano` (registered). The node `agx-orin` is currently `unreachable` with drift present — its detected roles and services are empty despite defined intent, indicating a connectivity or provisioning issue on that node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a host (e.g., `ai-master.home.lan`). |
| **Drift** | The difference between *defined* intent and *detected* reality. Zero drift means the system matches its declared configuration. |
| **Control plane** | The management layer that orchestrates and configures other nodes, as opposed to running workloads itself. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and deploy across multiple machines over SSH. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **LLM** | Large Language Model — a neural network trained on text data to generate and reason about language (e.g., Qwen, Llama). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference acceleration. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |
| **Raphael** | The custom web UI and RAG (Retrieval-Augmented Generation) system serving as the operator dashboard for this homelab. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern that combines a language model with a vector database to ground responses in retrieved documents. |
| **Playbook** | An Ansible YAML file defining a set of tasks to execute on target nodes. |
| **Inventory** | The Ansible manifest (`inventory.json`) listing all managed nodes, their addresses, and connection details. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:13 AM EST.*
