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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable over SSH for Ansible playbook execution and serves the Raphael web UI on a dedicated port.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard — the UI through which the homelab owner interacts with the fleet. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by discovery. No other services are defined, detected, or planned for this node.

### Model Workloads

`loaded_models` is an empty list (`[]`). This is by design: `ai-master` is not an inference node. Model serving is handled by:

- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` via `llama-server`
- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` via `llama-server`

### Drift Status

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web | raphael-web | none |

All three dimensions are in perfect alignment. No remediation is required.

## Deployment & Wiring

### Systemd Unit

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`). It is set to `enabled`, meaning it starts automatically on boot. The unit file is deployed and managed via Ansible playbooks from the `homelab-iac` repository (`~/homelab-iac`).

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH (Ansible) | TCP |

Port `8090` is the sole application-facing port. SSH access is used exclusively for Ansible orchestration — playbooks are issued from this node to the rest of the fleet.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the launch point for all configuration management. The IaC repository lives at `~/homelab-iac` and contains:

- **`profile_infra.yaml`** — the canonical node profile defining roles, services, and drift semantics
- **`inventory.json`** — the source of truth for live addresses, hardware specs, and variable interpolation
- **Playbooks** — [Ansible](/glossary#ansible) playbooks that push configuration to all registered nodes

The `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) records the last time inventory state was captured.

### Network Wiring

`ai-master` connects to the fleet via SSH. It does not run inference services, so no model-serving ports (like `8080`) are bound on this node. The Raphael web UI on port `8090` is the primary interface for monitoring and controlling the homelab.

### Fleet Context

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `agx-orin` | edge-ai-worker, strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | fast-tactician, inference | GTX 1080 Ti |
| `pihole` | DNS/network | none |

`ai-master` sits at the top of this hierarchy — it manages the others but does not compete with them for compute.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control Plane** | The management layer of a system — responsible for orchestration, configuration, and lifecycle decisions rather than direct workload execution. |
| **Drift** | The difference between *defined* intent (what the operator wants) and *detected* reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.lan`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **JSON** | JavaScript Object Notation — a lightweight data-interchange format used here for `inventory.json`. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and understand language. |
| **Orchestrator** | A system or role that coordinates and automates the deployment and management of other systems. |
| **SSH** | Secure Shell — a cryptographic network protocol for secure remote terminal access, commonly used by Ansible. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages services via unit files. |
| **Unit File** | A systemd configuration file (e.g., `raphael-web.service`) that defines how a service starts, stops, and behaves. |
| **YAML** | Yet Another Markup Language — a human-readable data serialization format widely used in configuration files and Ansible playbooks. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:12 PM EST.*
