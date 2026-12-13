# Compute Node: ai-master

## Purpose & Architecture

`ai-master` is the **control plane and Ansible orchestrator** for the homelab. It is a standard x86_64 machine with no GPU accelerator, serving as the central management node that drives configuration, deployment, and service lifecycle across the rest of the fleet. Its sole defined service is `raphael-web`, the web interface layer, running on port 8090.

Unlike the AI inference nodes (`agx-orin`, `maynard-Z170N-Gaming-5`), `ai-master` carries no model workloads. Its `loaded_models` list is empty. This is intentional: the node's role is orchestration, not computation. It issues playbooks, manages inventory state, and hosts the Raphael web UI that provides the operator-facing dashboard.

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

Hardware model, RAM, OS, init system, and Docker availability are resolved dynamically from `inventory.json` via variable interpolation in `profile_infra.yaml`. The node has no dedicated GPU — all inference work is offloaded to `agx-orin` (Jetson AGX Orin) and `maynard-Z170N-Gaming-5` (GTX 1080 Ti).

### Service: raphael-web

The single service on this node:

| Property | Value |
|---|---|
| Name | `raphael-web` |
| Port | `8090` |
| Unit | `raphael-web.service` |
| State | enabled / running |

`raphael-web` is the operator-facing web dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and detected as `running`, confirming zero drift. No future services are planned for this node.

### Endpoint

| Field | Source |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All endpoint values resolve from `inventory.json` at runtime. The node is registered (`registered: true`) and reachable via SSH for Ansible playbook execution.

### State Semantics

The homelab IaC uses a three-state model defined in `profile_infra.yaml`:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `ai-master`, defined and detected states are identical across all dimensions. No future work is scheduled.

## Deployment & Wiring

### Systemd Unit

`raphael-web` runs as a systemd unit (`raphael-web.service`) with state `enabled`, meaning it starts automatically on boot. The unit is managed through the node's init system (resolved dynamically via `${INVENTORY.ai-master.init}`).

### Port Map

| Service | Port | Protocol |
|---|---|---|
| `raphael-web` | `8090` | HTTP |

Port 8090 is the only exposed service port on `ai-master`. SSH access uses the port defined in `${INVENTORY.ai-master.ssh_port}`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory snapshot is dated `2026-12-03T13:50:21Z`. Playbooks target nodes by their registered endpoint addresses and SSH ports as defined in `inventory.json`.

### Fleet Context

`ai-master` does not run inference workloads. For reference, the inference nodes it orchestrates:

| Node | Accelerator | Model |
|---|---|---|
| `agx-orin` | Orin (nvgpu) | Qwen4-35B-A3B |
| `maynard-Z170N-Gaming-5` | GTX 1080 Ti | qwen2.5-coder-7b |

These nodes run `llama-server` on port 8080 and, in the case of `agx-orin`, also host `qdrant` (port 6333) and `raphael-rag` (port 8002). `ai-master` coordinates their configuration but does not host any of these services locally.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel workloads like AI inference. `ai-master` has none. |
| **HTTP** | HyperText Transfer Protocol — the protocol used by web browsers and servers to communicate. `raphael-web` serves on port 8090. |
| **RAM** | Random Access Memory — volatile memory used by the CPU for active processes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents before generating a response. Hosted on `agx-orin`, not here. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access, used by Ansible to reach nodes. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages unit files like `raphael-web.service`. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three capital letters (e.g., RAM, SSH). |
| **Unit** | A systemd unit file — a configuration file that tells systemd how to start, stop, and manage a service. |
| **x86_64** | The 64-bit instruction set architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:27 AM EST.*
