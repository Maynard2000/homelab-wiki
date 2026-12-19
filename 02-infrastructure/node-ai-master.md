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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and detected as `running`, confirming zero drift on service state.

No other services are defined, detected, or planned for this node. The `future` list is empty, meaning no additional workloads are slated for deployment here.

### Loaded Models

```
loaded_models: []
```

The empty model list is intentional. `ai-master` is not an inference node. Model serving is handled by:

- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` (GTX 1080 Ti)
- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (Jetson AGX Orin)

## Deployment & Wiring

### State Semantics

The node follows the homelab's three-state model defined in `profile_infra.yaml`:

| State | Meaning | ai-master Value |
|---|---|---|
| `defined` | Operator-authored intent | `active` |
| `detected` | Machine-observed reality | `active` |
| `future` | Planned work | `active` |

All three states agree. Drift is **none** across status, roles, and services. This means the node is operating exactly as intended with no configuration divergence.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file uses `${INVENTORY.ai-master.*}` variable interpolation to resolve hardware specs, endpoints, and service definitions at parse time.

Key orchestration responsibilities:

- **Inventory management**: Maintains `inventory.json` as the single source of truth for node addresses, specs, and connectivity.
- **Playbook execution**: Drives configuration and deployment across `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`, and other registered nodes.
- **Service lifecycle**: Manages `raphael-web.service` via systemd on the local node.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the only application-level port. SSH access uses the port defined in inventory.

### Systemd Unit

The `raphael-web.service` unit is the sole systemd-managed service on this node. It is configured as `enabled` (starts on boot) and confirmed `running` by discovery. No additional units, timers, or Docker containers are defined for `ai-master`.

### Drift Monitoring

The homelab's drift detection compares `defined` vs. `detected` across three dimensions:

1. **Status** — `active` vs. `active` ✓
2. **Roles** — `control-plane`, `ansible-orchestrator` match ✓
3. **Services** — `raphael-web` on `8090` running ✓

No drift is present. The node requires no remediation playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | **Infrastructure as Code** — managing servers and services through declarative config files (like YAML) instead of manual setup. |
| **SSH** | **Secure Shell** — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | **Fully Qualified Domain Name** — the complete domain name for a machine (e.g., `ai-master.home.lan`). |
| **Drift** | When a machine's *actual* state differs from its *defined* (intended) state. Zero drift = everything matches the plan. |
| **Defined / Detected / Future** | The three-state model: *defined* = what you want, *detected* = what's actually running, *future* = what's planned next. |
| **Orchestrator** | The node that runs automation tools (like Ansible) to configure other machines — the "conductor" of the fleet. |
| **Control Plane** | The management layer that oversees and coordinates other nodes, as opposed to doing heavy computational work itself. |
| **Systemd** | The init system and service manager on most modern Linux distributions. Units like `raphael-web.service` are managed by it. |
| **GPU** | **Graphics Processing Unit** — a specialized processor optimized for parallel math, used for AI inference. `ai-master` has none. |
| **RAM** | **Random Access Memory** — the working memory of a machine. Value resolved from inventory. |
| **Playbook** | An Ansible file containing a list of tasks to automate configuration across nodes. |
| **Inventory** | The JSON file (`inventory.json`) that lists all nodes, their IPs, specs, and connection details. |
| **Variable Interpolation** | Substituting placeholders like `${INVENTORY.ai-master.ip}` with real values from inventory at parse time. |
| **LLM** | **Large Language Model** — an AI model for text generation/inference. Not hosted on this node. |
| **RAG** | **

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:07 PM EST.*
