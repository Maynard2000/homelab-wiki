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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. No future services are planned for this node.

### Loaded Models

None. The `loaded_models` list is empty. This is by design — `ai-master` is an orchestration node, not an inference node.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) defines the desired state for every node in the fleet, and `ai-master` is the machine that pushes that state outward.

### Systemd Unit

The sole service on this node is managed via systemd:

- **Unit**: `raphael-web.service`
- **Port**: `8090`
- **State**: `enabled` (starts on boot)

The unit is defined in `profile_infra.yaml` under `ai-master.services.defined` and confirmed running under `ai-master.services.detected`. No drift exists between intent and reality.

### Drift Status

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web :8090 | raphael-web :8090 running | none |

Zero drift across all dimensions. The node is fully aligned with its declared intent.

### Relationship to Other Nodes

`ai-master` does not run inference workloads but depends on the inference nodes for the Raphael system's AI capabilities:

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

The Raphael web UI on `ai-master` likely proxies or coordinates with `llama-server` instances on the GPU nodes (port `8080` on both `agx-orin` and `maynard-Z170N-Gaming-5`) and the `raphael-rag` service (port `8002` on `agx-orin`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing systems via declarative YAML playbooks. |
| **Control plane** | The management layer of a system responsible for orchestration, configuration, and lifecycle — as opposed to the data plane, which handles actual workloads. |
| **Drift** | The difference between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Inference** | The act of running a trained AI model to produce outputs (e.g., generating text from an LLM). |
| **Inventory** | In Ansible, a structured list of managed nodes (hosts) with their connection details and variables. Here, `inventory.json`. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and understand human language. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and management of other systems. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAG** | Retrieval-Augmented Generation — a technique that enhances LLM outputs by fetching relevant context from a knowledge base before generating a response. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages services via unit files. |
| **Unit** | In systemd, a file that defines how a service, mount, or other resource should be managed (e.g., `raphael-web.service`). |
| **x86_64** | A 64-bit CPU architecture standard for Intel and AMD processors — the most common desktop/server architecture. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:34 PM EST.*
