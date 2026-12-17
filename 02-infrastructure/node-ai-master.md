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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service declared in the node's profile. No future services are planned.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design — `ai-master` is an orchestration node, not an inference node. Model serving is handled by:

- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` (GTX 1080 Ti)
- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (Jetson AGX Orin)

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed via a dedicated systemd unit file (`raphael-web.service`). It is set to `enabled`, meaning it starts automatically on boot. The unit is defined in the node's service manifest within `profile_infra.yaml` and is confirmed running by discovery.

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP (web UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | management access |

Port `8090` is the sole application-facing port. SSH access is used for Ansible orchestration and administrative operations.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued to the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like (defined), what it *actually* looks like (detected), and what is *planned* (future).

Drift is calculated by comparing `defined` vs. `detected` states. For `ai-master`, drift is **none** — the node is fully converged.

### Playbook & Inventory Integration

The node's configuration is captured in `profile_infra.yaml` under the `ai-master` key. Key structural elements:

- **`registered: true`** — the node is active in the fleet
- **`roles.defined`** — `control-plane`, `ansible-orchestrator`
- **`roles.detected`** — matches defined (no drift)
- **`services.defined`** — `raphael-web` on port `8090`
- **`services.detected`** — `raphael-web` confirmed running
- **`status.drift: none`** — fully converged

The inventory snapshot timestamp (`2026-12-03T13:50:21Z`) indicates the last time the infrastructure state was captured. All variable interpolation (`${INVENTORY.ai-master.*}`) resolves against `inventory.json` at playbook execution time.

### Relationship to Other Nodes

`ai-master` does not directly interact with inference workloads. It orchestrates them. The fleet topology is:

| Node | Role | GPU |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

`ai-master` issues the playbooks that configure and maintain the inference nodes, but does not host or route model traffic itself.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. |
| **Control plane** | The management layer of a system responsible for orchestration, configuration, and lifecycle — as opposed to the data plane, which handles actual workloads. |
| **Drift** | The difference between *defined* state (what should be) and *detected* state (what is). Zero drift means full convergence. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, commonly for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and configuration of other systems. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with a retrieval system to ground responses in external knowledge. |
| **SSH** | Secure Shell — a protocol for secure remote terminal access to a machine. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Unit file** | A systemd configuration file (e.g., `raphael-web.service`) that declares how a service should be run and managed. |
| **Variable interpolation** | The

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:43 PM EST.*
