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

All endpoint values resolve at runtime from `inventory.json`. The node is **registered** (`registered: true`), meaning it is actively tracked by the discovery pipeline.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the operator-facing web dashboard for the Raphael system. No other services are defined, detected, or planned for this node. The service is in `enabled` state (defined) and confirmed `running` (detected) — zero drift.

### Loaded Models

```
loaded_models: []
```

No LLM or inference models are loaded on `ai-master`. This is by design — the node's role is purely orchestration and UI hosting.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across the entire fleet.

The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest. It uses a three-state semantics model:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

### Drift Detection

For `ai-master`, drift is **none** across all dimensions:

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web :8090 | raphael-web :8090 (running) | none |

This clean state means no remediation playbooks are needed for this node.

### systemd Units

The node runs `raphael-web.service` as a systemd unit (init system resolved from inventory). This unit manages the Raphael web UI process on port `8090`.

### Network Exposure

| Port | Service | Access |
|---|---|---|
| `8090` | raphael-web | Operator dashboard |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Ansible orchestration |

Port `8090` is the primary user-facing port. SSH access enables Ansible to push playbooks to downstream nodes.

### Relationship to Other Nodes

`ai-master` does not directly serve inference. It orchestrates:

- **`agx-orin`** — Tier-2 deep strategist / edge AI worker (currently unreachable, drift present)
- **`maynard-Z170N-Gaming-5`** — Tier-1 fast tactician / bare-metal inference (active, running `qwen2.5-coder-7b`)
- **`orin-nano`** — Registered edge node
- **`pihole`** — DNS/network services

The control plane issues commands; the GPU nodes execute.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems via machine-readable config files rather than manual setup |
| **Ansible** | An automation tool that uses YAML playbooks to configure and deploy across multiple machines over SSH |
| **Drift** | The difference between defined intent (what should be) and detected reality (what is). Zero drift = perfect alignment |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`) |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference |
| **LLM** | Large Language Model — an AI model trained on text data for generation and reasoning tasks |
| **Orchestrator** | The node or tool that coordinates and directs work across other machines |
| **RAM** | Random Access Memory — volatile working memory of a computer |
| **Raphael** | The homelab's AI orchestration system; `raphael-web` is its operator dashboard |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and command execution |
| **systemd** | The init system and service manager on modern Linux; manages unit files that define how services start/stop |
| **TLA** | Three-Letter Acronym — shorthand abbreviations like GPU, RAM, SSH |
| **Unit** | In systemd context, a unit file describes a service, mount, timer, or other system resource |
| **x86_64** | The 64-bit processor architecture used by Intel and AMD desktop/server CPUs |

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:27 PM EST.*
