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

- **8090**: `raphael-web` service

### Systemd

- **raphael-web.service**: Manages the `raphael-web` service.

### Playbooks

- **orchestration.yml**: Main playbook for orchestrating the homelab.
- **inventory.yml**: Manages the inventory state and roles.
- **deploy.yml**: Deploys services across the homelab.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **x86_64**: A 64-bit version of the x86 instruction set architecture, commonly used in modern computers.
- **GPU**: Graphics Processing Unit, used for rendering graphics and performing complex calculations.
- **RAM**: Random Access Memory, the temporary storage used by a computer to hold data and programs that are currently being used.
- **OS**: Operating System, the software that manages computer hardware and software resources, providing common services for computer programs.
- **Init system**: A process that manages the startup and shutdown of a computer system.
- **Docker**: A platform that uses OS-level virtualization to package and run applications in software containers.
- **Ansible**: An automation tool that simplifies the deployment and management of applications across multiple systems.
- **Playbook**: A script written in YAML that defines a series of tasks to be executed by Ansible.
- **Inventory**: A list of all the systems that Ansible manages, along with their properties and roles.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:40 AM EST.*
