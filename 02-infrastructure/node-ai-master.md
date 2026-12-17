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

The endpoint block follows the standard homelab convention: all live addresses and specs resolve dynamically from `inventory.json` rather than being hardcoded in `profile_infra.yaml`. This keeps the IaC repo portable and avoids stale IP references after DHCP changes or re-provisioning.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled |

The detected state confirms `raphael-web` is **running** on port `8090`, matching the defined intent exactly. No future services are planned for this node.

This is the operator-facing Raphael dashboard — the web UI through which the homelab owner interacts with the fleet. It is distinct from `raphael-rag` (port `8002`), which runs on `agx-orin` and handles retrieval-augmented generation logic.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not run any LLM or inference workloads. Model serving is delegated entirely to:

- **`agx-orin`** — `llama-server` on port `8080` serving `Qwen4-35B-A3B-UD-IQ4_XS` (currently unreachable, drift present)
- **`maynard-Z170N-Gaming-5`** — `llama-server` on port `8080` serving `qwen2.5-coder-7b` (active, no drift)

## Deployment & Wiring

### Systemd

The `raphael-web.service` unit is defined with `state: enabled`, meaning it starts on boot via systemd. The init system is resolved dynamically from inventory (`${INVENTORY.ai-master.init}`), but in practice this is a standard Linux host running systemd.

### Ports & Network

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (HTTP) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (admin) |

Port `8090` is the only application-level port. SSH access is managed via the standard inventory-resolved port. No inference ports (`8080`, `6333`, `8002`) are opened on this node — those belong to `agx-orin` and `maynard-Z170N-Gaming-5`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repo lives at `~/homelab-iac` with the inventory snapshot dated `2026-12-03T13:50:21Z`. Key files:

- **`profile_infra.yaml`** — declarative node profiles (defined/detected/future state)
- **`inventory.json`** — live addresses, hardware specs, and connection details
- **`ARCHITECTURE.md`** — fleet-level architecture documentation

The state semantics follow a three-state model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

Drift is computed as the delta between `defined` and `detected`. For `ai-master`, drift is **none** — the node is in a clean, converged state.

### Playbook Targets

While `ai-master` is the orchestrator, it is not itself a target for most fleet-wide playbooks. Its own configuration (particularly `raphael-web.service`) is managed through the same Ansible framework, but the primary playbook flow runs *from* `ai-master` *to* the other nodes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `ai-master.home.lan`) |
| **SSH** | Secure Shell — encrypted remote terminal protocol for administering servers |
| **systemd** | The default init system and service manager on most modern Linux distributions |
| **Ansible** | An agentless automation tool that pushes configuration to remote nodes over SSH |
| **Drift** | The difference between what you *declared* a system should look like and what it *actually* looks like |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM pulls in external knowledge (e.g., from a vector DB) before answering |
| **LLM** | Large Language Model — the AI models (like Qwen) that generate text responses |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for fast AI inference |
| **DHCP** | Dynamic Host Configuration Protocol — the system that assigns IP addresses automatically |
| **Control Plane** | The management layer that orchestrates other nodes, as opposed to doing the actual work |
| **Orchestrator** | The node or tool that coordinates deployment and configuration across a fleet |
| **Vector DB** | A database optimized for storing and searching high-dimensional embeddings (e.g., Qdrant) |

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:14 AM EST.*
