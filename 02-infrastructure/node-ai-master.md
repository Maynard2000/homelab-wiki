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

The `raphael-web` service is the operator-facing dashboard — the primary UI through which the homelab owner interacts with the fleet. It is defined as `enabled` in intent and confirmed `running` in detection, contributing to the clean drift status.

No other services are defined, detected, or planned for this node. Its service footprint is intentionally minimal: it orchestrates, it does not serve inference.

### Model Workloads

`loaded_models: []` — confirmed empty. No LLM or vision models are loaded on `ai-master`. This is by design. For comparison:

| Node | Loaded Model | Accelerator |
|---|---|---|
| `ai-master` | *(none)* | none |
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | GTX 1080 Ti |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS` | Orin (nvgpu) |

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node push configuration to all registered fleet members. The `profile_infra.yaml` file serves as the single source of truth for node intent — roles, services, hardware specs, and expected state.

### Systemd Unit

The sole service unit is `raphael-web.service`, bound to port `8090`. It is enabled at boot and confirmed running. No other systemd units are managed on this node.

### Drift Monitoring

The `defined` vs. `detected` state model is central to the homelab's drift-detection approach:

- **Defined**: operator-authored intent; authoritative.
- **Detected**: machine-observed reality; read-only, refreshed by discovery.
- **Future**: planned work; excluded from drift calculations.

For `ai-master`, all three dimensions (status, roles, services) show zero drift. The node is in a fully converged state.

### Fleet Position

`ai-master` sits at the top of the management hierarchy. It does not participate in inference routing or model serving. Its network exposure is limited to SSH (for Ansible) and port `8090` (for the Raphael web UI).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **IaC** | *Infrastructure as Code* — managing servers and services through declarative config files rather than manual setup. |
| **FQDN** | *Fully Qualified Domain Name* — the complete domain name for a host (e.g., `ai-master.home.lan`). |
| **LLM** | *Large Language Model* — an AI model trained on text that can generate, summarize, and reason about language. |
| **RAM** | *Random Access Memory* — the working memory a machine uses to run processes. |
| **SSH** | *Secure Shell* — the encrypted protocol used to remotely log into and manage a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions; controls which services start at boot. |
| **UI** | *User Interface* — the visual dashboard or screen a human interacts with. |
| **Drift** | A mismatch between what you *intended* a system to look like (defined) and what it *actually* looks like (detected). |
| **Orchestrator** | The node or tool that coordinates and automates configuration changes across multiple machines. |
| **GPU** | *Graphics Processing Unit* — a specialized chip optimized for parallel math, commonly used for AI inference. |
| **nvgpu** | NVIDIA's GPU compute architecture, used in Jetson embedded modules like the AGX Orin. |
| **Playbook** | An Ansible file describing a sequence of configuration tasks to run on target machines. |
| **Inventory** | The structured list (JSON/YAML) of all managed nodes, their addresses, and their specs. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:16 PM EST.*
