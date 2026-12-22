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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable via SSH on its configured port for Ansible playbook execution.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service serves the operator-facing dashboard UI. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by discovery. No future services are planned for this node.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design — `ai-master` is the orchestration brain, not an inference worker.

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed by the node's init system (resolved from `${INVENTORY.ai-master.init}`). The unit is set to `enabled`, ensuring it starts on boot. No other systemd units are declared for this node in `profile_infra.yaml`.

### Ports

| Port | Service | Direction |
|---|---|---|
| `${INVENTORY.ai-master.ssh_port}` | SSH / Ansible | inbound |
| `8090` | `raphael-web` | inbound |

Port `8090` is the only application-level port. SSH access is required for Ansible orchestration — playbooks target this node as the control host that fans out to the rest of the fleet.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued. The IaC repo lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. All other nodes in the fleet are configured by playbooks executed from this machine.

The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative intent document. It declares `defined` state (operator-authored), `detected` state (machine-observed), and `future` state (planned work excluded from drift calculations). For `ai-master`, all three dimensions are in sync — drift is `none`.

### Relationship to Other Nodes

| Node | Role | Relationship |
|---|---|---|
| `agx-orin` | edge-ai-worker | configured by ai-master |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | configured by ai-master |
| `orin-nano` | registered | configured by ai-master |
| `pihole` | DNS | configured by ai-master |

`ai-master` does not participate in inference routing. It manages the fleet but delegates all model serving to GPU nodes.

### Drift Monitoring

Drift is calculated by comparing `defined` vs. `detected` state across status, roles, and services. For `ai-master`:

- **Status**: defined `active`, detected `active` — match
- **Roles**: defined `[control-plane, ansible-orchestrator]`, detected `[control-plane, ansible-orchestrator]` — match
- **Services**: defined `raphael-web:8090 enabled`, detected `raphael-web:8090 running` — match

Result: **drift: none**. No remediation playbooks are needed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control plane** | The node responsible for orchestrating, configuring, and managing other nodes — as opposed to running workloads itself. |
| **Drift** | The difference between *defined* intent (what the operator wants) and *detected* reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The first process started at boot that manages all other services (e.g., systemd, SysVinit). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents before generating a response. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access, used by Ansible to execute commands on remote nodes. |
| **Systemd** | The most common init system and service manager on modern Linux distributions; manages unit files like `raphael-web.service`. |
| **Unit file** | A systemd configuration file (`.service`, `.timer`, etc.) that defines how a service starts, stops, and restarts. |
| **x86_64** | The 64-bit CPU architecture used by most Intel and AMD desktop/server processors. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:07 PM EST.*
