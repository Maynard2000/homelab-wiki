# Compute Node: ai-master

## Purpose & Architecture

`ai-master` is the **control plane and Ansible orchestrator** for the homelab. It is a standard x86_64 machine with no GPU accelerator, serving as the central management node that drives configuration, deployment, and service lifecycle across the rest of the fleet. Its sole defined service is `raphael-web`, the web interface layer, running on port 8090.

Unlike the AI inference nodes (`agx-orin`, `maynard-Z170N-Gaming-5`), `ai-master` carries no model workloads. Its `loaded_models` list is empty. This is intentional: the node's role is orchestration, not computation. It issues playbooks, manages inventory state, and hosts the Raphael web UI that provides the operator-facing dashboard.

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

Hardware model, RAM, OS, init system, and Docker availability are resolved dynamically from `inventory.json` via variable interpolation in `profile_infra.yaml`. The node has no dedicated GPU — all inference work is offloaded to `agx-orin` (Jetson AGX Orin) and `maynard-Z170N-Gaming-5` (GTX 1080 Ti).

### Service: raphael-web

The single service on this node:

| Property | Value |
|---|---|
| Name | `raphael-web` |
| Port | `8090` |
| Unit | `raphael-web.service` |
| State | enabled / running |

`raphael-web` is the operator-facing web dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state, meaning the systemd unit is active and listening on port 8090. No future services are planned for this node.

### Endpoint & Connectivity

| Field | Source |
|---|---|
| IP address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All endpoint values resolve from `inventory.json`. The node is registered (`registered: true`) and reachable via SSH for Ansible playbook execution.

## Deployment & Wiring

### Systemd Unit

The service runs as a systemd unit named `raphael-web.service`. The init system is resolved dynamically from inventory (`${INVENTORY.ai-master.init}`), but the unit name and state are hardcoded in `profile_infra.yaml`:

- **Unit**: `raphael-web.service`
- **Declared state**: `enabled` (starts on boot)
- **Detected state**: `running` (currently active)

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |

Port 8090 is the only service port on this node. No inference ports (8080), vector DB ports (6333), or RAG API ports (8002) are present — those live on `agx-orin` and `maynard-Z170N-Gaming-5`.

### Ansible Orchestration Role

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repo lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative intent document, with the latest inventory snapshot dated `2026-12-03T13:50:21Z`.

### Drift Monitoring

The state semantics follow a three-layer model:

| Layer | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

For `ai-master`, all three layers align: status is `active` across defined, detected, and future. Drift is `none`. No reconciliation is needed.

### Fleet Context

`ai-master` sits at the top of a three-node AI compute tier:

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |

The control plane delegates all model serving to the inference nodes. `ai-master` itself runs zero models (`loaded_models: []`), keeping its resource footprint minimal and focused on orchestration duties.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via SSH. Playbooks written in YAML are executed from the orchestrator node. |
| **Control Plane** | The management layer of a distributed system. It issues commands, tracks state, and coordinates workloads — but does not run them itself. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. Zero drift means everything matches intent. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.local`), used for DNS-based addressing. |
| **GPU / nvgpu** | Graphics Processing Unit. `nvgpu` refers to the NVIDIA GPU available on Jetson boards for hardware-accelerated inference. |
| **IaC** | Infrastructure as Code — the practice of declaring and managing infrastructure through machine-readable config files (YAML, JSON) rather than manual setup. |
| **Orchestrator** | The node or process that initiates and sequences automated tasks across other nodes. On this homelab, `ai-master` fulfills this role via Ansible. |
| **Playbook** | An Ansible YAML file containing a list of tasks/roles to execute on target nodes. Stored in the `~/homelab-iac` repo. |
| **RAM** | Random Access Memory — the system's working memory, measured in gigabytes (GB). |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a vector database before generating a response. |
| **SSH** | Secure Shell — the protocol used for encrypted remote access. Ansible connects to nodes via SSH on the configured `ssh_port`. |
| **Systemd** | The init system and service manager for most modern Linux distributions. Services are defined as `.service` units and managed with `systemctl`. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from the initial letters of a phrase (e.g., RAM, DNS, IaC). |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs, as opposed to ARM-based architectures like `aarch64`. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:27 AM EST.*
