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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined, detected, or planned for this node.

### Loaded Models

```
loaded_models: []
```

Explicitly empty. This node does not host any LLM or inference model. All model serving is delegated to:

- **`agx-orin`** — Qwen4-35B-A3B-UD-IQ4_XS (via `llama-server` on port `8080`)
- **`maynard-Z170N-Gaming-5`** — qwen2.5-coder-7b (via `llama-server` on port `8080`)

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the **Ansible orchestrator** — the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

The state semantics follow a three-state model:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

Drift is calculated by comparing `defined` against `detected`. For `ai-master`, drift is **none** — the node is in full alignment.

### Systemd Unit

The sole service unit is `raphael-web.service`, bound to port `8090`. It is enabled at boot and confirmed running. No additional systemd units, Docker containers, or cron jobs are declared for this node in the canonical files.

### Network Exposure

| Port | Service | Exposure |
|---|---|---|
| `8090` | `raphael-web` | Dashboard UI |
| SSH | `${INVENTORY.ai-master.ssh_port}` | Management access |

The node exposes port `8090` for the Raphael dashboard and its SSH port for Ansible-driven management. No inference ports (e.g., `8080`) are opened on this node.

### Playbook & Inventory Flow

1. **Inventory source**: `~/homelab-iac/inventory.json` — single source of truth for IPs, hostnames, credentials, and hardware specs.
2. **State manifest**: `profile_infra.yaml` — declares roles, services, and expected state for every node.
3. **Orchestration**: `ai-master` executes Ansible playbooks from the `~/homelab-iac` repo, targeting all registered nodes.
4. **Discovery**: A discovery process refreshes `detected` state by probing each node's actual running services and status.

The architecture reference (`ARCHITECTURE.md`) confirms that live addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml`, keeping the declarative manifest portable across environments.

### Drift Monitoring

Because `ai-master` is both the orchestrator and a managed node, it monitors its own drift alongside the rest of the fleet. Current status:

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | `control-plane`, `ansible-orchestrator` | `control-plane`, `ansible-orchestrator` | none |
| Services | `raphael-web:8090` | `raphael-web:8090` (running) | none |

No remediation is required.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage multiple machines from a central control node. |
| **Control plane** | The management layer of a system — the node or service responsible for orchestrating, monitoring, and configuring other nodes rather than doing raw computation itself. |
| **Drift** | The difference between what you *declared* a system should look like (`defined`) and what it *actually* looks like (`detected`). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a machine (e.g., `ai-master.homelab.local`), including both hostname and domain. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure (servers, networks, services) through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate, summarize, and reason about language (e.g., Qwen, GPT). |
| **Orchestrator** | The component or node that coordinates and automates tasks across other systems — in this case, `ai-master` driving Ansible playbooks. |
| **Playbook** | An Ansible YAML file containing a list of tasks and configurations to apply to target machines. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given access to external documents (a vector database) to ground its answers in real data rather than relying solely on training knowledge. |
| **Systemd** | The default init system and service manager on most

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:59 PM EST.*
