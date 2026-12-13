# Orchestrator Ansible & Provisioning Roles

## Purpose & Architecture

The homelab's provisioning layer is driven by **Ansible**, orchestrated from the control plane node `ai-master` (`~/homelab-iac`). This repository serves as the single source of truth for infrastructure state across all cluster nodes. The architecture follows a **Cluster 3-State model**: every node is evaluated for **defined roles**, **detected roles**, and **future roles**, with drift flagged as `DRIFT` when defined and detected states diverge, or `SYNCED` when they match.

The Ansible controller on `ai-master` is intentionally **stateless** — it hosts the Raphael control plane (`raphael-web`) and the `homelab-iac` playbook repository, but does not itself serve as a target for heavy workloads. All live addresses and hardware specs resolve dynamically from two key files:

- **`inventory.json`** — maps hostnames to IP addresses and connection details.
- **`profile_infra.yaml`** — defines role slots, service assignments, and infrastructure profiles.

This dynamic resolution means no hardcoded IPs or stale references exist in playbooks. The system is designed so that **no automatic halt** ever occurs — changes require explicit Ansible playbook approval before execution.

### Node Role Slots

| Node / Role Slot | Active Hostname | Primary Responsibilities |
|:---|:---|:---|
| Control Plane | `ai-master` | Raphael control plane (`raphael-web`), Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Router (`raphael-router`), STT/TTS, Qdrant, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) |
| Tier-2 Deep Strategist | `agx-orin` | Deep reasoning, RAG mirror, vision/ML offload |

## Configuration & Components

### Inventory & Profile Files

The `inventory.json` file dynamically maps hostnames to IP addresses and connection details, ensuring that all nodes are correctly identified and configured. The `profile_infra.yaml` file defines the role slots, service assignments, and infrastructure profiles, providing a clear blueprint for the homelab's architecture.

### Playbooks & Roles

Ansible playbooks are organized into roles, each responsible for a specific aspect of the infrastructure. For example, the `llama-server` role is responsible for setting up the bare-metal GPU inference server, while the `raphael-router` role configures the router for the Sensory & RAG Hub.

## Deployment & Wiring

### Ports

- **22** — SSH for remote access.
- **80** — HTTP for web services.
- **443** — HTTPS for secure web services.

### Systemd Services

- **`ansible.service`** — Manages the Ansible controller service.
- **`raphael-web.service`** — Manages the Raphael control plane service.

### Playbooks

The `homelab-iac` repository contains a series of Ansible playbooks that are used to provision and manage the homelab's infrastructure. These playbooks are executed on the control plane node `ai-master` and are designed to be idempotent, meaning they can be run multiple times without causing any harm.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Ansible** — An open-source automation tool used for configuration management, application deployment, and task automation.
- **Cluster 3-State Model** — A model that evaluates nodes for defined roles, detected roles, and future roles, with drift flagged as `DRIFT` or `SYNCED`.
- **Inventory File** — A file that maps hostnames to IP addresses and connection details.
- **Profile File** — A file that defines role slots, service assignments, and infrastructure profiles.
- **Role** — A self-contained set of tasks and variables that can be reused in Ansible playbooks.
- **Playbook** — A script written in YAML that defines a series of tasks to be executed by Ansible.
- **Systemd** — A system and service manager for Linux operating systems.
- **SSH** — A network protocol that provides secure encrypted communication between two networked computers.
- **HTTP** — A protocol for transferring data over the World Wide Web.
- **HTTPS** — A protocol for transferring data over the World Wide Web with security features.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:56 PM EST.*
