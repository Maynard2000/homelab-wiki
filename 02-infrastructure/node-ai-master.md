# Compute Node: ai-master

## Purpose & Architecture

`ai-master` serves as the **control plane and Ansible orchestrator** for the homelab. It is a standard x86_64 machine without a GPU accelerator, acting as the central management node that drives configuration, deployment, and service lifecycle across the rest of the fleet. Its primary role is to issue playbooks, manage inventory state, and host the Raphael web UI for the operator-facing dashboard. Unlike the AI inference nodes (`agx-orin`, `maynard-Z170N-Gaming-5`), `ai-master` does not carry any model workloads. Its `loaded_models` list is empty, as its role is orchestration, not computation.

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

### Service: raphael-web

The single service on this node:

| Property | Value |
|---|---|
| Name | `raphael-web` |

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **8090**: Used by the `raphael-web` service for the web UI.

### systemd Services

The `ai-master` node runs a single systemd service:

| Service Name | Port | Unit File | State |
|---|---|---|---|
| `raphael-web.service` | 8090 | raphael-web.service | enabled & running |

### Playbooks

Ansible playbooks are used to manage the configuration and deployment of services on the `ai-master` node. The primary playbook is `deploy_ai_master.yml`, which ensures that the `raphael-web` service is installed and running.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **x86_64**: A 64-bit microprocessor architecture commonly used in servers and workstations.
- **GPU**: Graphics Processing Unit, used for parallel computing and rendering graphics.
- **RAM**: Random Access Memory, the temporary storage used by a computer to hold data and instructions.
- **OS**: Operating System, the software that manages computer hardware and software resources.
- **Init system**: A system that manages the startup and shutdown of services on a computer.
- **Docker**: A platform that uses OS-level virtualization to package and run applications in lightweight containers.
- **Ansible**: An automation tool that simplifies the deployment and management of IT infrastructure.
- **Playbook**: A set of instructions written in YAML that Ansible uses to automate tasks on remote machines.
- **Service**: A process that runs in the background and provides a specific function or set of functions to other processes or users.
- **Port**: A communication endpoint on a network device that allows for the transfer of data between devices.
- **systemd**: A system and service manager for Linux operating systems, providing a system and service manager that runs in the background and starts, stops, and manages system services.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:56 PM EST.*
