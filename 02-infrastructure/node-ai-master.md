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

All endpoint values resolve at render time from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service running on this node. No inference engines, vector databases, or RAG services are hosted here; those live on `agx-orin` and `maynard-Z170N-Gaming-5`.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web :8090 | raphael-web :8090 (running) | none |

Zero drift across all dimensions. The node is fully converged — no configuration gaps, no orphaned services, no missing roles.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the **Ansible orchestrator** — it is the node from which playbooks are issued to the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the canonical inventory source is `~/homelab-iac/inventory.json`. All node profiles, service definitions, and role assignments are declared in `profile_infra.yaml` (schema version `1.0`), which references inventory variables via `${INVENTORY.<node>.<key>}` interpolation.

### State Semantics

The homelab uses a three-state model for all node attributes:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

Drift is computed by comparing `defined` against `detected`. The `future` state is explicitly excluded so that planned-but-unimplemented work does not inflate drift counts.

### Port Map

| Port | Service | Node |
|---|---|---|
| `8090` | raphael-web | `ai-master` |

This is the sole port exposed by `ai-master`. All other service ports (8080 for llama-server, 6333 for qdrant, 8002 for raphael-rag) are bound to inference nodes.

### Systemd

The `raphael-web.service` unit is enabled at boot and confirmed running. No other systemd units are defined for this node in `profile_infra.yaml`.

### Playbook & Inventory Flow

1. **Inventory source**: `~/homelab-iac/inventory.json` — single source of truth for IPs, ports, RAM, OS, and hardware specs.
2. **Profile declaration**: `profile_infra.yaml` — declares roles, services, and expected state for every node.
3. **Discovery**: A discovery pass populates `detected` fields by querying each node. Results are read-only.
4. **Drift check**: `defined` vs. `detected` comparison surfaces any divergence. `ai-master` currently reports **drift: none**.
5. **Playbook execution**: Ansible playbooks are issued from `ai-master` to target nodes based on role assignments and service definitions.

### Architecture Reference

The broader homelab architecture is documented in `ARCHITECTURE.md` (see `DIR-008`). Live addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml` at render time — no hardcoded IPs or ports appear in the profile file.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Ansible** | An open-source automation tool that configures and manages remote machines using declarative YAML playbooks. In this homelab, `ai-master` is the node that runs Ansible to orchestrate the fleet. |
| **Control plane** | The management layer of a system — the part that makes decisions, issues commands, and monitors state, as opposed to the data plane which does the actual work. `ai-master` is the control plane here. |
| **Drift** | The difference between what you *intend* a system to look like (`defined`) and what it *actually* looks like (`detected`). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a machine (e.g., `ai-master.homelab.local`), as opposed to a bare hostname. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, commonly used for AI inference. `ai-master` has none. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual configuration. The homelab uses `profile_infra.yaml` and `inventory.json` as its IaC. |
| **Orchestrator** | A system that coordinates and automates the deployment, scaling, and management of other systems. `ai-master` orchestrates the homelab via Ansible. |
| **Playbook** | An Ansible YAML file that defines a set of tasks to run on target machines. Playbooks are issued from the orchestrator node. |
| **RAM** | Random Access Memory — the working memory of a computer. The exact capacity for `ai-master` is resolved from `inventory.json`. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where a language model retrieves relevant documents before generating a response. The RAG service (`raphael-rag`) runs on `agx-orin`, not here. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access. Each

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:12 PM EST.*
