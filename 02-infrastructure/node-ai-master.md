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

This is the **[Raphael](/glossary#raphael) web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, reinforcing its role as a lightweight control plane rather than a workload host.

### Model Workloads

None. The `loaded_models` list is explicitly empty. This node does not run `llama-server`, `qdrant`, or any inference stack. Those services are distributed across:

- **`agx-orin`** — `llama-server` (port `8080`, Qwen4-35B-A3B), `qdrant` (port `6333`), `raphael-rag` (port `8002`)
- **`maynard-Z170N-Gaming-5`** — `llama-server` (port `8080`, qwen2.5-coder-7b)

## Deployment & Wiring

### Systemd

The `raphael-web.service` unit is defined as `enabled` in `profile_infra.yaml` and detected as `running`, confirming it starts on boot and is currently active. No other systemd units are declared for this node.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with an inventory snapshot timestamp of `2026-12-03T13:50:21Z`.

### Port Map

| Port | Service | Node |
|---|---|---|
| `8090` | `raphael-web` | `ai-master` |
| `8080` | `llama-server` | `agx-orin` |
| `8002` | `raphael-rag` | `agx-orin` |
| `6333` | `qdrant` | `agx-orin` |
| `8080` | `llama-server` | `maynard-Z170N-Gaming-5` |

### Drift & State Semantics

The state model uses three dimensions:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `ai-master`, defined and detected match perfectly across status (`active`), roles (`control-plane`, `ansible-orchestrator`), and services (`raphael-web` on `8090`). Drift is **none**. No future roles or services are planned.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. |
| **Control plane** | The management layer responsible for orchestrating and coordinating other nodes, as opposed to running primary workloads. |
| **Drift** | The divergence between defined (intended) state and detected (actual) state on a node. Zero drift means intent matches reality. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.lan`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, commonly for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and lifecycle of services across multiple machines. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAM** | Random Access Memory — the system's working memory, measured here in gigabytes. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with a vector database to ground responses in external knowledge. |
| **SSH** | Secure Shell — the protocol used for encrypted remote access to a machine, typically on port 22 (or a custom port). |
| **Systemd** | The default init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Unit** | A systemd unit file — a configuration file that tells systemd how to manage a service, mount, timer, or other system component. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs, as opposed to ARM-based architectures like aarch64. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:41 AM EST.*
