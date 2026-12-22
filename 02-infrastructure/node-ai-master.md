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

This is the operator-facing dashboard — the web UI through which the homelab owner interacts with the fleet. The service is defined as `enabled` (systemd intent) and detected as `running` (machine reality), confirming zero drift on this service.

No other services are defined, detected, or planned for this node. Its `future` arrays for both services and roles are empty, indicating no scheduled expansions.

### Model Workloads

`loaded_models: []` — this node hosts no LLM or inference models. All model serving is delegated to:

- **`agx-orin`**: runs `Qwen4-35B-A3B-UD-IQ4_XS` via `llama-server` on port `8080`
- **`maynard-Z170N-Gaming-5`**: runs `qwen2.5-coder-7b` via `llama-server` on port `8080`

## Deployment & Wiring

### Systemd

The `raphael-web.service` unit is managed by systemd (the init system resolved from inventory). It is configured as `enabled`, meaning it starts automatically on boot. The service binds to port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with `profile_infra.yaml` as the authoritative state definition and `inventory.json` as the source of truth for live addresses and hardware specs.

The architecture follows a **defined vs. detected** model:

- **Defined**: operator-authored intent in `profile_infra.yaml` — authoritative
- **Detected**: machine-observed reality, refreshed by discovery — read-only
- **Future**: planned work, excluded from drift calculations

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is `none` across all dimensions.

### Network Topology

`ai-master` sits at the management layer. It does not expose inference endpoints. Its only network-facing service is `raphael-web` on port `8090`, which serves the dashboard UI. SSH access (port from inventory) is used for Ansible execution and administrative operations.

### Playbook & Inventory Structure

The homelab IaC repo (`~/homelab-iac`) contains:

- `profile_infra.yaml` — node state definitions, roles, services, drift tracking
- `inventory.json` — live hardware specs, IPs, ports, FQDNs
- `ARCHITECTURE.md` — high-level architecture documentation

Variable interpolation (`${INVENTORY.ai-master.*}`) in `profile_infra.yaml` pulls live values from `inventory.json` at parse time, keeping hardware-specific details out of the state file and avoiding duplication.

### Status

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 (running) | none |

The node is fully converged. No remediation playbooks are needed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled files rather than manual configuration |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `ai-master.home.lan`) |
| **Drift** | The difference between defined intent (what should be) and detected reality (what is). Zero drift means perfect convergence |
| **Defined** | Operator-authored intent in `profile_infra.yaml`; the authoritative desired state |
| **Detected** | Machine-observed reality, refreshed by automated discovery; read-only |
| **Future** | Planned work items excluded from drift calculations — not yet implemented |
| **Ansible** | An automation tool used to configure and manage fleets of machines via playbooks and inventory files |
| **Systemd** | The init system and service manager on Linux; manages unit files that define how services start, stop, and restart |
| **Unit** | A systemd unit file (e.g., `raphael-web.service`) that declares how a service should run |
| **LLM** | Large Language Model — AI models capable of text generation, inference, and reasoning |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, used here for AI inference acceleration |
| **Variable interpolation** | Substituting placeholders like `${INVENTORY.ai-master.ip}` with live values from `inventory.json` at parse time |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:02 AM EST.*
