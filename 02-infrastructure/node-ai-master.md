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

The `raphael-web` service is managed by systemd. The service file is located at `/etc/systemd/system/raphael-web.service` and is configured as follows:

```ini
[Unit]
Description=Raphael Web UI
After=network.target

[Service]
ExecStart=/usr/bin/raphael-web
Restart=always
User=raphael
Group=raphael

[Install]
WantedBy=multi-user.target
```

### Playbooks

Ansible playbooks are used to manage the configuration and deployment of services on the homelab. The main playbook for `ai-master` is located at `~/homelab-iac/playbooks/ai-master.yml`. The playbook includes tasks to install dependencies, configure services, and start the `raphael-web` service.

```yaml
---
- name: Configure ai-master
  hosts: ai-master
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name:
          - python3
          - python3-pip
        state: present

    - name: Install raphael-web
      pip:
        name: raphael-web
        state: present

    - name: Start raphael-web service
      systemd:
        name: raphael-web
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **x86_64**: A 64-bit version of the x86 instruction set architecture, commonly used in modern computers.
- **GPU**: Graphics Processing Unit, a specialized processor designed to accelerate the rendering of 3D graphics and other parallel computing tasks.
- **Ansible**: An open-source automation tool that simplifies IT infrastructure management by automating configuration management, application deployment, and task automation.
- **systemd**: A system and service manager for Linux operating systems, providing a system and service manager that runs as a background process and starts, stops, and manages services.
- **playbook**: A script written in YAML that defines a series of tasks to be executed by Ansible.
- **service**: A process or program that runs in the background and provides a specific function or set of functions to other programs or users.
- **drift**: The difference between the intended state and the actual state of a system or configuration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 10:35 AM EST.*
