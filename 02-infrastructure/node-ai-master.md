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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined, detected, or planned for this node.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not run any LLM or inference workloads. Model serving is handled by:

- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` (GTX 1080 Ti)
- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (Orin nvgpu), currently unreachable with drift present

## Deployment & Wiring

### Systemd Unit

The `raphael-web.service` unit is the sole systemd-managed service on `ai-master`. It is configured as `enabled` (starts on boot) and confirmed `running` at discovery time. The unit file itself lives outside the IaC repo; `profile_infra.yaml` tracks its name, port, unit name, and desired state.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac` on this node. Key files:

| File | Purpose |
|---|---|
| `profile_infra.yaml` | Declarative node profiles, roles, services |
| `inventory.json` | Live addresses, specs, credentials |
| `ARCHITECTURE.md` | High-level homelab architecture doc |

The `profile_infra.yaml` uses a three-state model for every attribute:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is **none** across all dimensions.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the only application-level port. SSH access uses the port defined in `inventory.json`.

### Inventory Snapshot

The current inventory snapshot timestamp is `2026-12-03T13:50:21Z`. All variable interpolations (`${INVENTORY.ai-master.*}`) resolve against this snapshot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **SSH** | Secure Shell — encrypted remote terminal protocol used to manage nodes |
| **LLM** | Large Language Model — AI model that generates text (e.g., Qwen, Llama) |
| **GPU** | Graphics Processing Unit — hardware accelerator used for AI inference |
| **FQDN** | Fully Qualified Domain Name — complete hostname like `ai-master.lan` |
| **Drift** | Mismatch between defined intent and detected reality on a node |
| **systemd** | Linux init system that manages services (start/stop/enable) |
| **Ansible** | Automation tool that pushes configuration to remote nodes via SSH |
| **Control plane** | The node responsible for managing and orchestrating other nodes |
| **Orchestrator** | The entity that issues deployment and configuration commands |
| **`profile_infra.yaml`** | The declarative file defining each node's roles, services, and expected state |
| **`inventory.json`** | The file containing live IP addresses, specs, and connection details |
| **Raphael** | The homelab's operator-facing web dashboard and knowledge system |
| **`raphael-web`** | The web UI service running on `ai-master` at port `8090` |
| **Registered** | Whether a node is actively tracked in the IaC inventory (`true`/`false`) |
| **Schema version** | Version tag (`1.0`) indicating the format version of `profile_infra.yaml` |

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:10 PM EST.*
