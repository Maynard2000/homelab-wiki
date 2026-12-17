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

The endpoint block is registered (`registered: true`) and resolved at runtime from `inventory.json`. SSH access from the orchestrator context uses the port declared here.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are declared, detected, or planned on this node.

### Loaded Models

```
loaded_models: []
```

The empty model list is intentional. `ai-master` is not an inference node. Model serving is handled by:

- `maynard-Z170N-Gaming-5` → `qwen2.5-coder-7b` on port `8080`
- `agx-orin` → `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080`

## Deployment & Wiring

### Systemd Unit

The `raphael-web.service` unit is the sole systemd-managed service on `ai-master`. It is declared with `state: enabled`, meaning it starts on boot. The detected state confirms it is actively running on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file references this inventory for all variable interpolation.

Key orchestration responsibilities:

- **Inventory management**: `inventory.json` is the single source of truth for live addresses, specs, and credentials.
- **Profile definition**: `profile_infra.yaml` declares defined/detected/future state for every node, enabling drift detection.
- **Playbook execution**: Configuration changes across the fleet are driven from this node.

### Drift Detection

The `state_semantics` in `profile_infra.yaml` define three layers:

| Layer | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

For `ai-master`, all three layers are consistent: `defined: active`, `detected: active`, `future: active`, with `drift: none`. This means the node is operating exactly as declared — no configuration drift has been detected.

### Network Exposure

`ai-master` exposes port `8090` for the Raphael web UI. As the orchestrator, it also needs outbound SSH connectivity to all registered fleet nodes on their respective `ssh_port` values. No inbound ports beyond `8090` are declared.

### Relationship to Other Nodes

| Node | Role | Relationship |
|---|---|---|
| `agx-orin` | edge-ai-worker | Managed by `ai-master` |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Managed by `ai-master` |
| `orin-nano` | registered | Managed by `ai-master` |
| `pihole` | registered | Managed by `ai-master` |

All fleet nodes are registered in `inventory.json` and their state is tracked via `profile_infra.yaml`. The `ai-master` node reads and writes these files as part of its orchestration loop.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. |
| **Control plane** | The management layer responsible for orchestrating, monitoring, and coordinating other nodes — as opposed to running workloads directly. |
| **Drift** | A mismatch between the declared (defined) state of a system and its actual (detected) state. Zero drift means everything matches intent. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and configuration of other systems. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. |
| **Raphael** | The custom web UI and RAG system built for this homelab, providing the operator dashboard and retrieval-augmented generation capabilities. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with a knowledge retrieval system to ground responses in factual data. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages services via unit files. |
| **Unit file** | A systemd configuration file (e.g., `raphael-web.service`) that defines how a service starts, stops, and behaves. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:55 PM EST.*
