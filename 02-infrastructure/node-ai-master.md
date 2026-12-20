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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service running on this node. No inference engines (llama-server, qdrant, raphael-rag) are deployed here; those live on `agx-orin` and `maynard-Z170N-Gaming-5`.

### State Semantics

The node's status follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

For `ai-master`, all three states are `active`, and drift is `none`. The `future` roles and services lists are empty, meaning no additional workloads are planned for this node.

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is `raphael-web.service`, bound to port `8090`. It is enabled at boot and confirmed running by discovery. No other systemd units are declared in the infrastructure profile for this node.

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |

No inference ports (8080 for llama-server, 6333 for qdrant, 8002 for raphael-rag) are present on this node.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks and profiles (including `profile_infra.yaml`) are authored and executed from this node, making it the single source of truth for fleet configuration.

### Inventory Snapshot

The current inventory snapshot is dated `2026-12-03T13:50:21Z`. The schema version is `1.0`. All node definitions, including `ai-master`, are resolved through variable interpolation against this inventory file.

### Relationship to Other Nodes

| Node | Role | GPU |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |

`ai-master` does not participate in inference. It manages the nodes that do.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `host.example.com`) that uniquely identifies a node on the network. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. |
| **RAM** | Random Access Memory — the system's working memory, measured here in gigabytes. |
| **SSH** | Secure Shell — the encrypted protocol used for remote terminal access and Ansible communication. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **drift** | The difference between defined intent (what the operator wants) and detected reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage fleets of machines over SSH. |
| **playbook** | An Ansible file containing ordered tasks that automate configuration, deployment, or maintenance across nodes. |
| **inventory** | The Ansible (and homelab) manifest — a JSON file listing every node, its address, hardware specs, and roles. |
| **control plane** | The management layer of a system — responsible for orchestration, configuration, and oversight rather than direct workload execution. |
| **orchestrator** | The component or node that coordinates and automates actions across other nodes in the fleet. |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web.service` on port `8090`. |
| **llama-server** | A lightweight LLM inference server (llama.cpp-based) running on GPU nodes, not on `ai-master`. |
| **qdrant** | A vector database used for RAG (Retrieval-Augmented Generation) workloads, deployed on `agx-orin`. |
| **RAG** | Retrieval-Augmented Generation — a technique that combines LLM inference with vector database lookups to ground responses in stored knowledge. |
| **profile_infra.yaml** | The canonical infrastructure profile that declares each node's hardware, roles, services, and drift status. |
| **inventory.json** | The runtime inventory file that provides concrete values (IPs, RAM, OS) for variable interpolation in profiles. |
| **variable interpolation** | The practice of using `${INVENTORY.node.property}` placeholders in YAML files that resolve to real values from `inventory.json` at runtime. |
| **schema_version** | A version marker (`1.0`) indicating the structural format of `profile_inf

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:52 AM EST.*
