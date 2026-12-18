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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. No future services are planned.

### Loaded Models

None. The `loaded_models` array is empty. This node does not run any LLM or inference workloads.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the **Ansible orchestrator** — the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

### State Semantics

The homelab uses a three-state model for all nodes:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

For `ai-master`, `defined` and `detected` are in perfect alignment — both show `active` status, both roles (`control-plane`, `ansible-orchestrator`) match, and the single service (`raphael-web` on port `8090`) is confirmed running. Drift is **none**.

### Systemd

The `raphael-web.service` unit is managed by the system init system (resolved dynamically via `${INVENTORY.ai-master.init}`). It is set to `enabled`, meaning it starts on boot. No other systemd units are declared for this node.

### Network Exposure

The only declared port is **8090** for `raphael-web`. SSH access is available on `${INVENTORY.ai-master.ssh_port}`. No other inbound ports are defined.

### Fleet Position

`ai-master` sits at the top of the control hierarchy. It does not participate in inference routing or model serving. The GPU nodes handle all AI workloads:

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuration management and application deployment. Uses YAML-based playbooks to configure machines over SSH. |
| **Control plane** | The management layer that orchestrates and monitors other nodes, as opposed to running workloads itself. |
| **Drift** | A mismatch between `defined` (intended) state and `detected` (actual) state. Zero drift means the node matches its declared configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and understand language. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and management of other systems. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. |
| **Raphael** | The operator-facing web UI for this homelab, served by `raphael-web.service` on port 8090. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files (services, mounts, timers). |
| **Unit** | A systemd unit file that defines a service, mount point, timer, or other system resource. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:53 PM EST.*
