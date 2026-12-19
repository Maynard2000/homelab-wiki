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

All endpoint values are resolved at runtime from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The Raphael web UI is the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state — no drift.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design: `ai-master` is the orchestration brain, not an inference worker.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

### State Semantics

The homelab uses a three-state model across all nodes:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

On `ai-master`, `defined` and `detected` are in full alignment. Drift is **none**.

### systemd

The `raphael-web.service` unit is managed by the system init system (resolved dynamically via `${INVENTORY.ai-master.init}`). It is set to `enabled`, meaning it starts on boot. Port `8090` is the sole externally-facing port on this node.

### Fleet Position

`ai-master` sits at the top of the management hierarchy. It does not participate in the inference tier structure (`tier-1-fast-tactician`, `tier-2-deep-strategist`) that governs `maynard-Z170N-Gaming-5` and `agx-orin` respectively. Its architecture reference is documented in `ARCHITECTURE.md` under `DIR-008`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.home.lan`) |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages which services start on boot and stay running |
| **Drift** | The difference between what is *defined* (intended configuration) and what is *detected* (actual running state); zero drift means perfect alignment |
| **Ansible** | An automation tool used to configure, provision, and manage multiple machines from a central control node using YAML-based playbooks |
| **Control plane** | The management layer responsible for orchestrating and coordinating other nodes, as opposed to the data plane which handles actual workloads |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference |
| **Raphael** | The operator-facing web UI for the homelab, served by `raphael-web.service` on port `8090` |
| **`profile_infra.yaml`** | The authoritative state manifest describing all nodes, their roles, services, hardware, and drift status |
| **`inventory.json`** | The source of truth for live addresses, specs, and connection details; referenced by variable interpolation throughout the IaC |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:50 AM EST.*
