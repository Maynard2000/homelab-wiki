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

This is the **Raphael web UI** — the operator-facing dashboard for interacting with the homelab's AI stack. It is the only service on this node, reinforcing its role as a lightweight control plane rather than a workload host.

### Loaded Models

```
loaded_models: []
```

No models are loaded. This is intentional — `ai-master` does not perform inference. Model serving is handled by:

- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` (GTX 1080 Ti)
- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (Jetson AGX Orin)

## Deployment & Wiring

### Systemd

The `raphael-web.service` unit is defined with `state: enabled`, meaning it starts on boot. Detection confirms it is actively `running` on port `8090`. No drift exists between the defined and detected service state.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with the inventory source at `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest, using a three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

### Port Map

| Port | Service | Node |
|---|---|---|
| `8090` | `raphael-web` | `ai-master` |

This is the sole port exposed by `ai-master`. All other service ports (`6333`, `8002`, `8080`) belong to inference nodes.

### Drift Status

```
defined: active
detected: active
drift: none
```

The node is fully converged. No remediation playbooks are needed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.home.local`). |
| **Drift** | The difference between *defined* intent and *detected* reality. Zero drift means the system matches its declared configuration. |
| **Control Plane** | The management layer that orchestrates and configures other nodes, as opposed to running user workloads directly. |
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage fleets of machines over SSH. |
| **Systemd** | The init system and service manager for Linux; `.service` units define how daemons start, stop, and restart. |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel workloads like AI inference. `ai-master` has none. |
| **x86_64** | The 64-bit instruction set architecture used by most Intel/AMD desktop and server CPUs. |
| **Raphael** | The homelab's AI orchestration stack; `raphael-web` is its browser-based operator dashboard on port `8090`. |
| **`inventory.json`** | The runtime-resolved source of truth for node addresses, hardware specs, and connection details. |
| **`profile_infra.yaml`** | The declarative state manifest describing each node's roles, services, and drift status. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:22 PM EST.*
