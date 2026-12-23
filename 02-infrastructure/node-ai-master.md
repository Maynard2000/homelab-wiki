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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, consistent with the node's orchestration-only role. No inference engines, vector databases, or RAG services run here; those are deployed to `agx-orin` and `maynard-Z170N-Gaming-5`.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not host any LLM or vision model. Inference is handled by:

- **`agx-orin`** — `llama-server` on port `8080` serving `Qwen4-35B-A3B-UD-IQ4_XS`
- **`maynard-Z170N-Gaming-5`** — `llama-server` on port `8080` serving `qwen2.5-coder-7b`

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts automatically on boot. The detected state confirms it is currently `running` on port `8090`.

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH (Ansible) | TCP |

Port `8090` is the sole application-facing port. SSH access is used by the Ansible orchestrator role to push configuration to downstream nodes.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the launch point for all Ansible playbooks in the homelab. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks target registered nodes defined in `profile_infra.yaml`, which declares each node's roles, services, and expected state.

The orchestration flow:

1. **Inventory resolution** — `profile_infra.yaml` reads `inventory.json` for live addresses and specs.
2. **Role assignment** — Each node's `defined` roles are matched against detected reality.
3. **Service lifecycle** — Playbooks ensure services match their `defined` state (enabled/running).
4. **Drift detection** — The `drift` field compares `defined` vs. `detected` across status, roles, and services. Current drift is **none**.

### Drift Status

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | `control-plane`, `ansible-orchestrator` | same | none |
| Services | `raphael-web` :8090 | `raphael-web` :8090 running | none |

No configuration drift exists. The node's declared intent and observed reality are fully aligned.

### Relationship to Other Nodes

| Node | IP | Role |
|---|---|---|
| `ai-master` | `${INVENTORY.ai-master.ip}` | control-plane |
| `agx-orin` | `${INVENTORY.agx-orin.ip}` | edge-ai-worker |
| `maynard-Z170N-Gaming-5` | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` | bare-metal-inference |
| `pihole` | `${INVENTORY.pihole.ip}` | DNS |

`ai-master` does not directly serve inference requests. It orchestrates the fleet and presents the Raphael dashboard. All model serving is delegated to GPU nodes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. |
| **Control plane** | The management layer responsible for orchestrating, monitoring, and directing other nodes — as opposed to doing raw compute work. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means the system matches its specification. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator optimized for parallel computation, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and understand language (e.g., Qwen, GPT). |
| **Orchestrator** | A system or role that coordinates and automates the deployment and lifecycle of services across multiple nodes. |
| **RAG** | Retrieval-Augmented Generation — a technique that enhances LLM output by fetching relevant context from a vector database before generating a response. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access, commonly used for server administration. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Unit** | In systemd, a unit file describes a service, mount, timer, or other system resource. `raph

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:50 PM EST.*
