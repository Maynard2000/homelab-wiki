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

The endpoint block follows the standard homelab convention: address, SSH port, and FQDN are all resolved from `inventory.json` at render time, keeping `profile_infra.yaml` portable across environments.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, reinforcing its role as a lightweight control plane rather than a workload host. The service is defined as `enabled` (systemd boot persistence) and detected as `running` (live state), with zero drift.

### Loaded Models

```
loaded_models: []
```

No models are loaded. This is by design — `ai-master` is not an inference node. Model serving is handled by:

- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` (GTX 1080 Ti)
- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (Orin nvgpu)

## Deployment & Wiring

### Systemd Unit

The `raphael-web.service` unit is managed by systemd (resolved via `${INVENTORY.ai-master.init}`). It is configured as `enabled`, meaning it starts automatically on boot. The service binds to port **8090**.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks and profiles (including `profile_infra.yaml`) are authored and maintained on this node.

### Network Exposure

Only port `8090` (Raphael web UI) is exposed. SSH access uses the standard port defined in `${INVENTORY.ai-master.ssh_port}`. No inference ports (8080, 6333, 8002) are open on this node — those are bound to the GPU-equipped workers.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 (running) | none |

All three dimensions are in perfect sync. The node is registered (`registered: true`) and fully operational.

### Relationship to Other Nodes

| Node | IP | Role |
|---|---|---|
| `ai-master` | `${INVENTORY.ai-master.ip}` | control-plane |
| `maynard-Z170N-Gaming-5` | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` | tier-1 inference |
| `agx-orin` | `${INVENTORY.agx-orin.ip}` | tier-2 inference |

`ai-master` orchestrates the fleet but does not participate in inference routing. The Raphael web UI on port `8090` provides the operator dashboard that likely queries the inference nodes for model status and health.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.lan`) |
| **Drift** | Mismatch between defined intent (what you declared) and detected reality (what's actually running) |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, used here for AI inference |
| **RAM** | Random Access Memory — the system's working memory |
| **SSH** | Secure Shell — encrypted remote terminal access to a machine |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **Ansible** | An agentless automation tool that uses SSH to configure and manage remote machines via playbooks |
| **Playbook** | An Ansible script (YAML) describing a sequence of configuration tasks to execute |
| **Control plane** | The management layer that orchestrates and monitors other nodes, as opposed to running workloads itself |
| **Orchestrator** | The component that coordinates deployment and configuration across multiple machines |
| **Inventory** | The structured list of all managed nodes, their addresses, and hardware specs (`inventory.json`) |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using the first letter of each word |

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:06 AM EST.*
