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

- **raphael-web.service**: Manages the Raphael web UI service.

### Playbooks

- **control-plane.yml**: Deploys and configures the control plane components.
- **ansible-orchestrator.yml**: Configures Ansible to manage the homelab.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **x86_64**: A 64-bit version of the x86 instruction set architecture, commonly used in modern computers.
- **GPU**: Graphics Processing Unit, used for parallel computation and rendering graphics.
- **RAM**: Random Access Memory, the temporary storage used by a computer to hold data and programs that are currently being used.
- **OS**: Operating System, the software that manages computer hardware and software resources, providing common services for computer programs.
- **Init system**: The process that starts other processes on a computer, typically at boot time.
- **Docker**: A platform that uses OS-level virtualization to package and run applications inside lightweight, portable containers.
- **Ansible**: An open-source automation tool that automates application deployment, configuration management, and task automation.
- **Control plane**: The part of a system responsible for managing and coordinating the other components.
- **Orchestrator**: A system or tool that manages and coordinates the deployment and operation of applications and services.
- **Drift**: The difference between the intended state and the actual state of a system, often used in configuration management to detect changes that need to be addressed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:44 PM EST.*
