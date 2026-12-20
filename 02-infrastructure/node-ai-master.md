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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`), set to `enabled` at boot, and confirmed `running` by discovery. No other services are defined, detected, or planned for this node.

### Loaded Models

None. The `loaded_models` list is empty. This is by design — `ai-master` is not an inference node.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across the entire fleet. The `profile_infra.yaml` file serves as the single source of truth for node intent (defined state), service definitions, and drift detection logic.

### Systemd Units

The node runs one systemd-managed service:

- **`raphael-web.service`** — binds to port `8090`, enabled at boot, currently running. This serves the Raphael dashboard UI.

### Drift Detection

The state semantics follow a three-state model defined in `profile_infra.yaml`:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

For `ai-master`, all three states align — `defined: active`, `detected: active`, `future: active` — yielding **drift: none**. The defined roles (`control-plane`, `ansible-orchestrator`) match detected roles exactly. The defined service (`raphael-web` on port `8090`) matches the detected service. No remediation is needed.

### Network Exposure

The only exposed port is **8090** for the Raphael web UI. SSH access is available on the configured `${INVENTORY.ai-master.ssh_port}`. No inference ports (e.g., 8080 for llama-server) are open on this node, unlike the GPU-equipped nodes.

### Relationship to Other Nodes

| Node | Role | GPU |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

`ai-master` orchestrates the fleet but delegates all model inference. The `maynard-Z170N-Gaming-5` runs `qwen2.5-coder-7b` on port `8080`. The `agx-orin` runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (currently unreachable with drift present).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control plane** | The node responsible for managing and coordinating other nodes, rather than doing direct workload computation. |
| **Drift** | A mismatch between the operator's defined intent (`defined`) and what is actually observed on the machine (`detected`). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI model inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | The component or node that initiates and coordinates automated tasks across multiple machines. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. |
| **Raphael** | The custom web UI and RAG system built for this homelab, providing the operator dashboard. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents before generating a response. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages daemons via unit files. |
| **x86_64** | The 64-bit CPU architecture used by most Intel and AMD desktop/server processors. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:30 AM EST.*
