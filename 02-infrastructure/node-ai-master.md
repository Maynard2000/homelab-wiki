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

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **Port 8090**: `raphael-web` service, accessible from the local network.

### Systemd Services

- **raphael-web.service**: Manages the `raphael-web` service, ensuring it starts automatically and runs continuously.

### Playbooks

- **Orchestration Playbooks**: Located in `~/homelab-iac/playbooks/orchestration/`, these playbooks manage the configuration and deployment of services across the homelab.
- **Inventory Management**: Playbooks in `~/homelab-iac/playbooks/inventory/` ensure that the inventory state is up-to-date and that all nodes are correctly configured.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **x86_64**: A 64-bit microprocessor architecture commonly used in servers, workstations, and personal computers.
- **GPU**: Graphics Processing Unit, used for parallel processing of large data sets, such as in machine learning and AI inference.
- **Ansible**: An open-source automation tool that automates application deployment, configuration management, and application orchestration.
- **Systemd**: A system and service manager for Linux operating systems, providing a system and service manager that runs in the background and starts, stops, and manages system services.
- **Inventory**: A list of all the resources in a homelab, including servers, storage, and network devices, used to manage and automate their configuration and deployment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:19 AM EST.*
