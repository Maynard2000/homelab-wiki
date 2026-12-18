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

The Raphael web UI is the operator-facing dashboard served on port **8090**. It is the only service on this node — no inference engines, no vector databases, no RAG endpoints. Those live on the worker nodes:

- **`agx-orin`** hosts `qdrant` (6333), `raphael-rag` (8002), and `llama-server` (8080)
- **`maynard-Z170N-Gaming-5`** hosts `llama-server` (8080) serving `qwen2.5-coder-7b`

### State Semantics

The node's status block follows the homelab's three-state model defined in `profile_infra.yaml`:

| State | Value | Meaning |
|---|---|---|
| `defined` | `active` | Operator-authored intent |
| `detected` | `active` | Machine-observed reality |
| `future` | `active` | Planned state |
| `drift` | `none` | No divergence |

Because `defined` matches `detected` across status, roles, and services, `ai-master` is in a clean, drift-free state. No remediation playbooks are needed.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the **source of truth for Ansible execution**. The IaC repository lives at `~/homelab-iac`, and the inventory snapshot is tracked at `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across all registered fleet members.

Key paths:

| Path | Purpose |
|---|---|
| `~/homelab-iac/` | IaC repository root |
| `~/homelab-iac/inventory.json` | Live inventory data |
| `~/homelab-iac/profile_infra.yaml` | Node profiles & state |
| `~/homelab-iac/ARCHITECTURE.md` | Architecture documentation |

### Service Management

The `raphael-web` service runs as a systemd unit (`raphael-web.service`) on port 8090. It is enabled at boot and currently running. As the sole service, it has no dependencies on other local units.

### Network Exposure

`ai-master` exposes port **8090** for the Raphael web dashboard. SSH access is available on `${INVENTORY.ai-master.ssh_port}`. No other ports are defined or detected.

### Fleet Position

`ai-master` sits at the top of the orchestration hierarchy. It does not participate in inference routing or model serving. Worker nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`) are managed *by* this node via Ansible playbooks. The `pihole` node is also registered and managed from here.

### Drift Monitoring

Drift detection compares `defined` (intent) against `detected` (reality) across:

- **Status** — is the node active and reachable?
- **Roles** — do assigned roles match observed capabilities?
- **Services** — are defined services running on expected ports?

For `ai-master`, all three dimensions are clean. The `future` list is empty, meaning no planned role or service additions are queued.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage remote machines over SSH |
| **Drift** | The divergence between declared intent (`defined`) and observed reality (`detected`); indicates config has been manually changed or a service has failed |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`) |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference |
| **RAM** | Random Access Memory — volatile working memory; measured in GB on these nodes |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a vector database before generating a response |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart |
| **Unit** | A systemd unit file — a configuration file describing a single service, mount, timer, or other system resource |
| **x86_64** | The 64-bit instruction set architecture used by most Intel and AMD desktop/server CPUs |
| **Control plane** | The management layer of a system that orchestrates and configures other nodes, as opposed to the data plane which handles actual workloads |
| **Orchestrator** | A system or node that coordinates the deployment and lifecycle of services across multiple machines |
| **Inventory** | A structured record (here, `inventory.json`) of all known nodes, their addresses, hardware specs, and current state |
| **Profile** | A YAML-defined snapshot of a node's expected configuration, roles, services, and status used for drift detection |

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:24 AM EST.*
