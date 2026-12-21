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

All endpoint values resolve from `inventory.json` at profile-load time. The node is reachable over SSH on the configured port for Ansible playbook execution.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard — the web UI through which the homelab owner interacts with the fleet. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by discovery. No future services are planned for this node.

### State Semantics

The node's status block follows the homelab's three-state model:

- **defined**: `active` — operator-authored intent
- **detected**: `active` — machine-observed reality
- **future**: `active` — planned state (no change expected)
- **drift**: `none` — no divergence between intent and reality

This clean state means no remediation playbooks are needed. Any change to the node's configuration should be made in `profile_infra.yaml` first (updating `defined`), then pushed via Ansible to reconcile `detected`.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the node from which Ansible playbooks are executed against the rest of the fleet. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative profile that both documents and validates the desired state of every node.

Because `ai-master` is the orchestrator, it requires:

- SSH access to all registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`, and any others)
- The `homelab-iac` repository cloned locally
- [Ansible](/glossary#ansible) installed and configured with the correct inventory path

### Service Wiring

The `raphael-web` service listens on port **8090** and is managed by systemd via `raphael-web.service`. To verify or restart:

```bash
systemctl status raphael-web.service
sudo systemctl restart raphael-web.service
```

No reverse proxy or additional port forwarding is documented for this node in the canonical files. Port 8090 is accessed directly.

### Inventory Snapshot

The current inventory snapshot timestamp is `2026-12-03T13:50:21Z`. All variable interpolations (`${INVENTORY.ai-master.*}`) resolve against this snapshot. When hardware or network changes occur, `inventory.json` must be updated and the snapshot refreshed to keep `profile_infra.yaml` accurate.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|---|---|---|
| `agx-orin` | edge-ai-worker | Managed by ai-master |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Managed by ai-master |
| `orin-nano` | registered | Managed by ai-master |
| `pihole` | registered | Managed by ai-master |

`ai-master` does not depend on any other node for its own operation. It is the root of trust for configuration management.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control plane** | The node responsible for managing, orchestrating, and monitoring other nodes — as opposed to running workloads itself. |
| **Drift** | A divergence between the operator's defined intent (`defined`) and the machine's observed reality (`detected`). Zero drift means everything matches. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `ai-master.homelab.local`) that uniquely identifies a host on the network. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | The component or node that coordinates and automates tasks across multiple systems. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages services via unit files. |
| **Unit file** | A systemd configuration file (e.g., `raphael-web.service`) that defines how a service starts, stops, and restarts. |
| **Variable interpolation** | Substituting placeholders like `${INVENTORY.ai-master.ip}` with actual values from a source file at runtime. |
| **YAML** | Yet Another Markup Language — a human-readable data format used for configuration files in Ansible and this homelab's IaC. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:06 PM EST.*
