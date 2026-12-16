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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined or detected on this node.

### Loaded Models

None. The `loaded_models` array is empty. This is by design — `ai-master` is not an inference node.

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed by the node's init system (resolved from `${INVENTORY.ai-master.init}`). The unit is set to `enabled`, meaning it starts on boot. The service listens on port **8090**.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued to the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative intent document, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow the homelab convention:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

### Drift Status

All three dimensions report **no drift**:

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web :8090 | raphael-web :8090 (running) | none |

This clean state means no remediation playbooks are needed for `ai-master` at this time.

### Fleet Context

For reference, `ai-master` sits alongside these nodes:

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `orin-nano` | registered | per inventory |

`ai-master` does not participate in inference routing. It manages the nodes that do.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **Control plane** | The management layer of a system — the component that orchestrates, configures, and monitors other nodes rather than doing direct work. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. Zero drift means everything matches. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The process that starts and manages services on boot (e.g., `systemd`, `sysvinit`). |
| **Orchestrator** | A system or node that coordinates and automates the deployment and lifecycle of other systems. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAM** | Random Access Memory — the working memory of a computer. |
| **Raphael** | The custom web UI and RAG system built for this homelab, serving as the operator dashboard. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with a knowledge retrieval system to ground responses in real data. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The most common init system and service manager on modern Linux distributions. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:00 AM EST.*
