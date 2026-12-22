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

The `raphael-web` service serves the operator-facing dashboard UI. It is the only workload on this node — no inference engines, no vector databases, no RAG endpoints. Those live on `agx-orin` (ports `6333`, `8002`, `8080`) and `maynard-Z170N-Gaming-5` (port `8080`).

### Loaded Models

```
loaded_models: []
```

Empty by design. This node does not load or serve any language models.

## Deployment & Wiring

### Systemd Unit

The `raphael-web.service` unit is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by discovery. This means:

- The unit is registered with the system init manager (resolved from `${INVENTORY.ai-master.init}`).
- It starts automatically on boot.
- It binds to port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks target the other registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`) over SSH using their configured endpoints.

### Port Map

| Port | Service | Node |
|---|---|---|
| `8090` | `raphael-web` | `ai-master` |

This is the sole port exposed by `ai-master`. All other homelab service ports are bound on inference or edge nodes.

### Drift Monitoring

The node's status is tracked across three dimensions:

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | `control-plane`, `ansible-orchestrator` | same | none |
| Services | `raphael-web` on `8090` | `raphael-web` running on `8090` | none |

No drift means the operator's declared intent in `profile_infra.yaml` is fully satisfied by the machine's observed state. Any future divergence (e.g., a service stopping, a role change) would surface here during the next discovery cycle.

### Relationship to Other Nodes

`ai-master` does not participate in the inference tier hierarchy:

- **Tier 1** (`maynard-Z170N-Gaming-5`): fast tactical inference, runs `qwen2.5-coder-7b` on a GTX 1080 Ti.
- **Tier 2** (`agx-orin`): deep strategic inference, runs `Qwen4-35B-A3B-UD-IQ4_XS` on Jetson AGX Orin, plus `qdrant` and `raphael-rag`.
- **Control plane** (`ai-master`): orchestration only, no models, no GPU.

This separation keeps the control plane lightweight and ensures that management operations are never competing with GPU-bound inference workloads for resources.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control plane** | The management layer of a system responsible for orchestration, configuration, and lifecycle — as opposed to the data/compute plane. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means they match. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The process that starts and manages services on boot (e.g., `systemd`, `sysvinit`). |
| **Orchestrator** | A node or tool that coordinates and automates tasks across multiple machines. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute on target nodes. |
| **RAG** | Retrieval-Augmented Generation — a technique that combines LLM responses with retrieved context from a vector database. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd unit** | A service definition file managed by `systemd`, the init system on most modern Linux distributions. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:24 PM EST.*
