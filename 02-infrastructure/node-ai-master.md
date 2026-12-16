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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in intent and confirmed `running` in detection, with zero drift.

No other services are defined, detected, or planned for this node. The `future` list is empty, meaning no additional workloads are slated for deployment here.

### Loaded Models

```
loaded_models: []
```

This node hosts **zero models**. All LLM inference is handled by:

- `agx-orin` → `Qwen4-35B-A3B-UD-IQ4_XS` (port 8080)
- `maynard-Z170N-Gaming-5` → `qwen2.5-coder-7b` (port 8080)

## Deployment & Wiring

### Systemd

The `raphael-web.service` unit is the sole systemd-managed service on this node. It is configured as `enabled`, meaning it starts automatically on boot. Detection confirms it is currently `running` on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with `profile_infra.yaml` serving as the authoritative state manifest. The inventory snapshot date is `2026-12-03T13:50:21Z`.

Key orchestration responsibilities:

- **Inventory management**: `inventory.json` holds live addresses, specs, and credentials for all nodes.
- **State semantics**: The three-state model (`defined` → operator intent, `detected` → machine reality, `future` → planned work) drives drift calculations. `ai-master` itself shows zero drift.
- **Playbook execution**: Configuration changes across the fleet are pushed from this node.

### Network Exposure

| Port | Service | Access |
|---|---|---|
| `8090` | `raphael-web` | Operator dashboard |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Management access |

The node exposes port `8090` for the Raphael web UI and its configured SSH port for remote management. No inference ports (e.g., 8080) are open on this node.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 | none |

The node is fully aligned — no remediation playbooks are needed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain (e.g., `ai-master.homelab.local`) |
| **systemd** | The default init system and service manager on most modern Linux distributions |
| **Ansible** | An agentless automation tool that pushes configuration to remote nodes over SSH using YAML playbooks |
| **Drift** | The difference between *defined* intent (what should be) and *detected* reality (what is). Zero drift = perfect alignment |
| **Control plane** | The management layer that orchestrates and configures other nodes, as opposed to doing the actual compute work |
| **GPU** | Graphics Processing Unit — a specialized chip optimized for parallel math, used here for AI model inference |
| **LLM** | Large Language Model — an AI model trained on text that can generate, summarize, and reason about language |
| **RAM** | Random Access Memory — volatile working memory; capacity determines how many models/services fit on a node |
| **Docker** | A platform for running applications in isolated containers, providing consistent environments |
| **Playbook** | An Ansible YAML file containing a list of tasks/roles to execute against target nodes |
| **Inventory** | The `inventory.json` file listing all nodes, their addresses, specs, and credentials |
| **x86_64** | The 64-bit processor architecture used by Intel and AMD desktop/server CPUs |
| **aarch64** | The 64-bit ARM processor architecture used by NVIDIA Jetson boards and Apple Silicon |

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:21 PM EST.*
