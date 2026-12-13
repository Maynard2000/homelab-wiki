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
| State | enabled (defined) / running (detected) |

`raphael-web` is the operator-facing web dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is set to `enabled`, meaning it starts automatically on boot. The detected state confirms it is currently running on port 8090.

### Endpoint

| Property | Value |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH Port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All endpoint values resolve from `inventory.json`. SSH access to this node is the mechanism through which Ansible playbooks are dispatched to the rest of the fleet.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are executed. The IaC repository lives at `~/homelab-iac`, and the authoritative inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) defines the desired state for every node in the fleet, including `ai-master` itself.

The state semantics follow a three-column model:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `ai-master`, all three columns align: defined is `active`, detected is `active`, and future is `active`. There are no future roles or services planned, and drift is `none`.

### Systemd Unit

The `raphael-web.service` unit is the only systemd-managed service on this node. It is configured as `enabled` in the defined state and confirmed `running` in the detected state. No additional units, timers, or socket-activation entries are declared.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP (web UI) |
| SSH | `sshd` (default) | SSH (Ansible) |

Port 8090 is the only application-level port declared in `profile_infra.yaml` for this node. SSH access is implied by the Ansible orchestrator role and the `ssh_port` endpoint field.

### Relationship to Other Nodes

`ai-master` does not run inference workloads but depends on the inference nodes for the Raphael system to function end-to-end:

| Node | Role | Key Service |
|---|---|---|
| `ai-master` | control-plane | `raphael-web` (`:8090`) |
| `agx-orin` | tier-2-deep-strategist | `llama-server` (`:8080`) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | `llama-server` (`:8080`) |

The web UI on `ai-master` likely proxies or references the inference endpoints on the other nodes, but no reverse-proxy or gateway service is declared on `ai-master` itself in the current profile.

### Drift & Health

Drift is **none** across all dimensions. The node's defined intent, detected reality, and future plans are fully aligned. No remediation playbooks are needed. The `loaded_models` list is empty, which is correct for a control-plane node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control Plane** | The management layer of a system — the node(s) responsible for orchestration, configuration, and coordination rather than direct workload execution. |
| **Drift** | The difference between the *defined* (intended) state and the *detected* (actual) state of a node. Zero drift means intent matches reality. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including hostname and domain suffix (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI/ML inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and management of other systems. |
| **Playbook** | An Ansible file (YAML) containing a list of tasks/roles to execute on target nodes. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote terminal access, commonly used by Ansible to reach managed nodes. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files (services, timers, sockets). |
| **Unit** | A systemd resource definition file (e.g., `raphael-web.service`) that describes how to start, stop, and manage a service. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs, as opposed to ARM-based architectures like `aarch64`. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:53 PM EST.*
