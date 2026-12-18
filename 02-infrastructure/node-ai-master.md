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

The Raphael web UI is the operator-facing dashboard served on port **8090**. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state — no drift.

### Loaded Models

```
loaded_models: []
```

This node hosts **zero models**. It is not an inference target.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across all registered fleet members. The `profile_infra.yaml` file serves as the single source of truth for node intent — it defines what each node *should* look like, and discovery refreshes the *detected* state for drift comparison.

### Systemd Unit

The sole service unit is `raphael-web.service`, bound to port `8090`. It is enabled at boot and currently running. No other systemd units are declared for this node in the infrastructure profile.

### Drift & State Semantics

The state model uses three layers:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `ai-master`, all three layers agree: status is `active`, roles are `control-plane` and `ansible-orchestrator`, and the single service `raphael-web` is running on port `8090`. Drift is **none**.

### Fleet Position

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |

`ai-master` sits above the inference tier. It does not serve models; it configures and monitors the nodes that do.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled files rather than manual configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.home.local`). |
| **Drift** | The difference between *defined* intent and *detected* reality. Zero drift means the node matches its declared specification exactly. |
| **Ansible** | An open-source automation tool used here as the orchestrator to push configuration, deploy services, and manage fleet state from `ai-master`. |
| **systemd** | The init system and service manager on Linux. Units (`.service` files) define how daemons start, stop, and restart. |
| **Control Plane** | The management layer responsible for orchestration, configuration, and monitoring — as opposed to the data/compute plane that does the actual work. |
| **Raphael** | The operator-facing web UI hosted on `ai-master` at port `8090`, providing dashboard visibility into the homelab. |
| **`profile_infra.yaml`** | The canonical infrastructure profile declaring each node's hardware, roles, services, and expected state. Serves as the single source of truth for intent. |
| **`inventory.json`** | The runtime inventory file providing concrete values (IPs, RAM, OS versions) that `profile_infra.yaml` interpolates via `${INVENTORY.*}` variables. |
| **GPU / nvgpu** | Graphics Processing Unit — a hardware accelerator for parallel computation. `nvgpu` refers to NVIDIA's GPU driver stack on Jetson platforms. |
| **Tier-1 / Tier-2** | Inference tier classification. Tier-1 (`maynard`) handles fast tactical queries; Tier-2 (`agx-orin`) handles deeper strategic reasoning. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:55 AM EST.*
