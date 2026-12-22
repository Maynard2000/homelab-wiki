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

All endpoint values resolve at runtime from `inventory.json`. The IaC repo lives at `~/homelab-iac`, and the inventory snapshot is dated `2026-12-03T13:50:21Z`.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the operator-facing Raphael dashboard. No other services are defined, detected, or planned for this node. The service is declared as `enabled` in the defined state and confirmed `running` in the detected state — zero drift.

### Loaded Models

```
loaded_models: []
```

No models are loaded. This is by design: `ai-master` is orchestration-only. Model inference is handled by:

- **`agx-orin`** — `llama-server` on port `8080` serving `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **`maynard-Z170N-Gaming-5`** — `llama-server` on port `8080` serving `qwen2.5-coder-7b`

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`). It is declared `enabled` in `profile_infra.yaml`, meaning it starts on boot. The detected state confirms it is actively running on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository at `~/homelab-iac` contains:

- **`profile_infra.yaml`** — the canonical node profile with defined/detected/future state for all nodes
- **`inventory.json`** — the live inventory source providing IP addresses, SSH ports, FQDNs, RAM, OS, and Docker availability via `${INVENTORY.*}` interpolation

### Network Topology

`ai-master` communicates with the fleet over SSH. Its own SSH port is resolved from `${INVENTORY.ai-master.ssh_port}`. The Raphael web UI is accessible on port `8090`. No other inbound ports are defined for this node.

### Drift Monitoring

The state semantics follow a three-tier model:

- **Defined** — operator-authored intent; authoritative
- **Detected** — machine-observed reality; read-only, refreshed by discovery
- **Future** — planned work; excluded from drift calculations

For `ai-master`, all three tiers align: status is `active` across defined, detected, and future. Drift is `none`. No remediation playbooks are needed.

### Playbook Targets

Since `ai-master` is the orchestrator, it is the *source* of playbooks rather than a target. However, its own service state (`raphael-web.service`) is managed through the same Ansible inventory and profile system, ensuring consistency with the rest of the fleet.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage multiple machines from a central control node. |
| **Control Plane** | The management layer of a system — the node(s) responsible for coordinating, configuring, and monitoring other nodes rather than doing the actual work. |
| **Drift** | The difference between what you *intend* a system to look like (defined state) and what it *actually* looks like (detected state). Zero drift means everything matches. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a machine, e.g., `ai-master.homelab.local`. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, commonly used for AI inference and training. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files (like YAML) rather than manual processes. |
| **Inventory** | In Ansible, the structured list of all managed machines and their connection details (IP, SSH port, credentials). Here, `inventory.json`. |
| **Orchestrator** | The component or node that initiates and coordinates automated tasks across other machines — in this case, `ai-master` running Ansible playbooks. |
| **RAM** | Random Access Memory — the working memory of a computer. Measured in gigabytes (GB). |
| **Raphael** | The custom web UI/dashboard for this homelab, served by `raphael-web.service` on port `8090` from `ai-master`. |
| **SSH** | Secure Shell — the encrypted protocol used to remotely access and manage machines. |
| **Systemd** | The init system and service manager on most modern Linux distributions. It starts, stops, and monitors services (units). |
| **Unit** | In systemd, a unit is a service definition file (e.g., `raphael-web.service`) that tells systemd how to start and manage a particular process. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs, as opposed to ARM-based architectures like `aarch64`. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:25 AM EST.*
