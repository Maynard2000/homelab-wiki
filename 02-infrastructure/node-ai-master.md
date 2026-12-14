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

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in intent and confirmed `running` in detection, contributing to the zero-drift status.

### Loaded Models

```
loaded_models: []
```

No models are loaded on this node. This is by design — `ai-master` is not an inference node.

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed by the system init system (resolved from `${INVENTORY.ai-master.init}`). The unit is set to `enabled`, ensuring it starts on boot. Detection confirms it is actively running on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued to the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the authoritative state manifest, using a `defined / detected / future` three-state model:

- **Defined**: Operator-authored intent; authoritative.
- **Detected**: Machine-observed reality; read-only, refreshed by discovery.
- **Future**: Planned work; excluded from drift calculations.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 | none |

The node is fully healthy with zero drift across all dimensions.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **IaC** | **Infrastructure as Code** — managing servers and services through declarative config files (like YAML) instead of manual setup. |
| **SSH** | **Secure Shell** — encrypted remote-login protocol used to manage machines over the network. |
| **FQDN** | **Fully Qualified Domain Name** — a machine's complete domain name (e.g., `ai-master.homelab.local`). |
| **Drift** | When the *actual* state of a machine diverges from the *intended* state defined in config files. Zero drift = perfect alignment. |
| **Defined / Detected / Future** | The three-state model used in `profile_infra.yaml`: *defined* = what you want, *detected* = what's real, *future* = what's planned. |
| **Systemd** | The init system and service manager on most modern Linux distros; controls which services start at boot. |
| **Ansible** | An automation tool that pushes configuration and commands to multiple machines from a single control node. |
| **Control Plane** | The node responsible for managing and coordinating other nodes, rather than doing heavy work itself. |
| **Raphael** | The custom web UI/dashboard for this homelab, served by `raphael-web.service` on port 8090. |
| **GPU / Accelerator** | A specialized chip for parallel computation (AI inference). `ai-master` has none — it's CPU-only. |
| **Inventory** | The `inventory.json` file listing all nodes, their IPs, specs, and connection details. |
| **Playbook** | An Ansible script (written in YAML) that automates tasks across the fleet. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:00 AM EST.*
