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
| Registered | `true` |

All endpoint values resolve at runtime from `inventory.json`. The node is registered and reachable — detected status is `active`, matching defined intent.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and detected as `running`, confirming zero drift on the service layer.

No other services are defined, detected, or planned (`future: []`). The node is intentionally lean: one service, one purpose.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not host any LLM or inference workloads. Model serving is handled by:

- **`agx-orin`** — `Qwen4-35B-A3B-UD-IQ4_XS` via `llama-server` on port `8080`
- **`maynard-Z170N-Gaming-5`** — `qwen2.5-coder-7b` via `llama-server` on port `8080`

## Deployment & Wiring

### Systemd Unit

The `raphael-web` service is managed via `raphael-web.service`, a systemd unit file. The unit is set to `enabled` (starts on boot) and confirmed `running` at discovery time. No additional units, timers, or socket-activation configs are defined for this node.

### Ports & Network

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the sole application-facing port. SSH access uses the port defined in `inventory.json`. No firewall rules, reverse proxies, or additional listeners are declared in the canonical files for this node.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is `none` across all dimensions.

### Playbook & Inventory Integration

The node's configuration is declared in `profile_infra.yaml` under `nodes.ai-master`. All hardware specs use `${INVENTORY.ai-master.*}` variable interpolation, meaning the YAML is a template — actual values are injected from `inventory.json` at parse time. This keeps the profile portable across environments and avoids hardcoding IPs, RAM sizes, or OS versions.

The node is registered (`registered: true`) and participates in fleet discovery. Its roles (`control-plane`, `ansible-orchestrator`) are both defined and detected, meaning the discovery process has confirmed the node is fulfilling its declared purpose.

### Drift Monitoring

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | 2 | 2 | none |
| Services | 1 | 1 | none |
| Models | 0 | 0 | none |

Zero drift across all dimensions. The node is in a clean, converged state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address (e.g., `ai-master.homelab.local`) |
| **LLM** | Large Language Model — an AI model trained on text, used for generation and reasoning tasks |
| **RAM** | Random Access Memory — the working memory of a machine, measured in gigabytes |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **GPU** | Graphics Processing Unit — a specialized chip for parallel computation, commonly used for AI inference |
| **Drift** | The gap between what you declared (intent) and what a machine is actually doing (reality) |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages daemons via unit files |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage multiple machines from a central node |
| **Control Plane** | The management layer that orchestrates and monitors other nodes, as opposed to doing the actual work |
| **Orchestrator** | A system or node that coordinates tasks and deployments across a fleet of machines |
| **YAML** | Yet Another Markup Language — a human-readable data format used extensively in config files and playbooks |
| **HTTP** | HyperText Transfer Protocol — the foundation of data communication on the web |
| **TCP** | Transmission Control Protocol — a reliable, connection-oriented network protocol underlying most traffic |
| **Socket Activation** | A systemd feature where a service starts only when a connection arrives on a port, rather than at boot |
| **Variable Interpolation** | Replacing a placeholder like `${INVENTORY.ai-master.ip}` with its actual value at parse time |
| **Schema Version**

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:21 AM EST.*
