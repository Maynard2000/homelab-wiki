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

All endpoint values resolve at runtime from `inventory.json`. The node is **registered** (`registered: true`) and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in intent and confirmed `running` in detection, with no drift.

No other services are defined, detected, or planned (`future: []`). This is intentionally lean: `ai-master` is a management node, not a workload host.

### Loaded Models

```
loaded_models: []
```

Empty by design. No LLM or inference models are loaded on this node.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the **Ansible orchestrator** — it is the node from which playbooks are issued to the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-state model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

### Systemd Unit

The sole service is managed via systemd:

- **Unit**: `raphael-web.service`
- **Port**: `8090`
- **State**: `enabled` (starts on boot)

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 (running) | none |

Zero drift across all dimensions. The node is fully converged.

### Fleet Context

`ai-master` sits alongside these nodes in the fleet:

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `orin-nano` | (registered) | (varies) |
| `pihole` | DNS/ad-blocking | none |

The architecture follows a hub-and-spoke model: `ai-master` orchestrates, GPU nodes compute.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **Control Plane** | The management layer responsible for orchestrating, deploying, and monitoring other nodes — as opposed to running workloads itself. |
| **Drift** | A mismatch between *defined* intent (what the operator wants) and *detected* reality (what the machine actually reports). Zero drift means full convergence. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through declarative, version-controlled configuration files rather than manual setup. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and reason about language (e.g., Qwen, Llama). |
| **Orchestrator** | The component or node that coordinates and automates tasks across other systems — here, `ai-master` runs Ansible playbooks fleet-wide. |
| **Raphael** | The homelab's operator-facing web dashboard and RAG (Retrieval-Augmented Generation) system, served via `raphael-web.service` on port `8090`. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern that combines a language model with a knowledge retrieval system (like a vector database) to ground responses in factual data. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote terminal access to servers. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Unit File** | A systemd configuration file (e.g., `raphael-web.service`) that declares how a service should be launched and managed. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs, as opposed to ARM-based architectures like aarch64. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:56 PM EST.*
