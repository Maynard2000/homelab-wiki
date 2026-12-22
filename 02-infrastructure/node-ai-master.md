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

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service declared in `profile_infra.yaml` for this node, and detection confirms it is running on port `8090`. No future services are planned.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This node does not run any LLM or inference workloads.

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts automatically on boot. The init system is resolved dynamically from inventory (`${INVENTORY.ai-master.init}`), but the unit naming convention (`*.service`) confirms systemd is the process supervisor.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative intent document — it defines what each node *should* look like, and discovery refreshes the `detected` state to compare against it.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the sole application-facing port. SSH access is required for Ansible orchestration tasks.

### Drift Monitoring

The `profile_infra.yaml` tracks drift across three dimensions:

- **Status**: defined `active`, detected `active` → no drift
- **Roles**: defined and detected both list `control-plane` and `ansible-orchestrator` → no drift
- **Services**: defined `raphael-web` on `8090`, detected `raphael-web` on `8090` running → no drift

The `future` arrays are empty for roles, services, and status, meaning no planned changes are pending for this node.

### Relationship to Other Nodes

`ai-master` does not directly serve inference traffic. Instead, it orchestrates the fleet:

- **`agx-orin`** — runs `qdrant` (port `6333`), `raphael-rag` (port `8002`), and `llama-server` (port `8080`) with model `Qwen4-35B-A3B-UD-IQ4_XS`
- **`maynard-Z170N-Gaming-5`** — runs `llama-server` (port `8080`) with model `qwen2.5-coder-7b`

The Raphael web UI on `ai-master:8090` provides the operator interface that ties these backend services together, giving a unified view of the homelab's AI capabilities.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing systems. Playbooks written in YAML describe desired state; Ansible enforces it over SSH. |
| **Control plane** | The management layer of a system — the component that issues commands, monitors state, and coordinates other nodes, rather than doing the primary workload itself. |
| **Drift** | The difference between *defined* intent (what the operator says should be true) and *detected* reality (what the machine actually reports). Zero drift means intent and reality are in sync. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including both the hostname and the domain suffix (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. `ai-master` has none; other nodes carry NVIDIA GPUs. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. The homelab uses `profile_infra.yaml` as its IaC source of truth. |
| **LLM** | Large Language Model — an AI model trained on text data to generate and understand language. Examples in this homelab include `Qwen4-35B-A3B` and `qwen2.5-coder-7b`. |
| **Orchestrator** | A system or role that coordinates and automates the deployment, configuration, and lifecycle of other systems. `ai-master` orchestrates the fleet via Ansible. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. Capacity is resolved dynamically from inventory. |
| **Raphael** | The custom web UI and RAG (Retrieval-Augmented Generation) system built for this homelab. The web interface runs on `ai-master:8090`; the RAG backend runs on `agx-orin:8002`. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model's responses are grounded in retrieved documents from a vector database, reducing hallucination. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote terminal access. Used by Ansible to execute playbooks on target nodes. |
| **Systemd** | The init system and service manager for most modern Linux distributions. Manages background services (daemons) via unit

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:53 PM EST.*
