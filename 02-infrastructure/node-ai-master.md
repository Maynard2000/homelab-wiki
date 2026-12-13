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

### systemd

The `raphael-web` service is managed by systemd. The service file is located at `/etc/systemd/system/raphael-web.service` and is defined as follows:

```ini
[Unit]
Description=Raphael Web UI
After=network.target

[Service]
Type=simple
User=raphael
Group=raphael
ExecStart=/usr/local/bin/raphael-web
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### Playbooks

Ansible playbooks are used to manage the configuration and deployment of services on the `ai-master`. The main playbook is located at `~/homelab-iac/playbooks/ai-master.yml` and is defined as follows:

```yaml
---
- name: Configure ai-master
  hosts: ai-master
  become: yes
  tasks:
    - name: Ensure raphael-web is installed
      apt:
        name: raphael-web
        state: present

    - name: Ensure raphael-web service is running
      service:
        name: raphael-web
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **x86_64**: A 64-bit version of the x86 instruction set architecture, commonly used in modern computers.
- **GPU**: Graphics Processing Unit, a specialized processor designed to accelerate the rendering of 3D graphics and other complex calculations.
- **RAM**: Random Access Memory, a type of volatile memory used to store data that the CPU needs quick access to.
- **OS**: Operating System, the software that manages computer hardware and software resources, providing common services for computer programs.
- **Init system**: A process that manages the startup and shutdown of a computer, starting and stopping services and processes.
- **Docker**: A platform that uses OS-level virtualization to package and run applications in software containers.
- **Ansible**: An open-source automation tool that automates application deployment, configuration management, and application orchestration.
- **Playbook**: A script written in YAML that defines a series of tasks to be executed by Ansible.
- **Service**: A process that runs in the background and provides a specific function or set of functions to other processes or users.
- **Drift**: The difference between the intended state and the actual state of a system, which can lead to inconsistencies and errors if not addressed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 11:56 AM EST.*
