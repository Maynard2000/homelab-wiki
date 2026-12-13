# Compute Node: worker-01

## Purpose & Architecture

`worker-01` is a **diskless Alpine Linux compute node** registered in the homelab cluster. Its role badge — `diskless-alpine-worker` — signals a minimal-footprint, stateless machine designed to execute workloads without persistent local storage. The node boots over the network (PXE or similar), runs entirely in RAM, and relies on remote storage or ephemeral scratch space for any transient data.

This architecture serves two goals:

1. **Zero-maintenance operation** — no disk wear, no OS drift, no patch fatigue. Reboot equals a clean slate.
2. **Elastic capacity** — because the node carries no local state, it can be re-imaged, replaced, or scaled without data migration concerns.

The node currently runs **no defined services** (`services.defined: []`, `services.detected: []`). It is a bare compute resource, ready to accept workloads as the cluster's needs evolve. Its `future` role of `seaweedfs-volume` indicates a planned expansion into distributed object storage, which would give the cluster a horizontally-scalable S3-compatible layer.

### Current Status

| Field | Value |
|---|---|
| Status (defined) | active |
| Status (detected) | unreachable |
| Drift | present |
| Loaded models | *(none)* |
| Role (defined) | diskless-alpine-worker |
| Role (detected) | diskless-alpine-worker |

Defined and detected states are out of alignment — drift is present.

## Configuration & Components

### Hardware & OS

All hardware specs are templated from the central inventory (`${INVENTORY.worker-01.*}`), meaning the actual values live in `~/homelab-iac/inventory.json` and are injected at profile-render time. This keeps `profile_infra.yaml` portable across environments.

| Property | Source |
|---|---|
| Hardware model | `${INVENTORY.worker-01.hardware}` |
| Memory | `${INVENTORY.worker-01.ram_gb} GB` |
| OS | `${INVENTORY.worker-01.os}` |
| Init System | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Networking

- **IP Address**: `${INVENTORY.worker-01.ip}`
- **SSH Port**: `${INVENTORY.worker-01.ssh_port}`
- **FQDN**: `${INVENTORY.worker-01.fqdn}`

### Roles

- **Defined**: `diskless-alpine-worker`
- **Detected**: `diskless-alpine-worker`
- **Future**: `seaweedfs-volume`

### Services

- **Defined**: `[]`
- **Detected**: `[]`
- **Future**: `[]`

### Status

- **Defined**: `active`
- **Detected**: `unreachable`
- **Future**: `active`
- **Drift**: `present`
- **Loaded Models**: `[]`

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **PXE Boot**: Typically uses port 67 (DHCP) and 68 (TFTP)
- **SSH**: `${INVENTORY.worker-01.ssh_port}` (default 22)
- **HTTP/HTTPS**: 80, 443 (if services are deployed)

### systemd

- **Network Configuration**: Managed by `systemd-networkd`
- **Diskless Boot**: Uses `systemd-boot` with `initramfs`

### Playbooks

- **Inventory Management**: `ansible-galaxy collection install community.general`
- **Role Assignment**: `ansible-playbook assign_role.yml --extra-vars "node=worker-01 role=diskless-alpine-worker"`
- **Service Deployment**: `ansible-playbook deploy_services.yml --extra-vars "node=worker-01"`

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **PXE**: Preboot Execution Environment — a network protocol that allows a computer to boot from a network.
- **DHCP**: Dynamic Host Configuration Protocol — a network protocol used to automatically configure the IP address of a device on a network.
- **TFTP**: Trivial File Transfer Protocol — a simple file transfer protocol used for booting and configuration.
- **SSH**: Secure Shell — a network protocol providing secure encrypted communication between two computers.
- **HTTP/HTTPS**: Hypertext Transfer Protocol/Secure — protocols used for transmitting data over the internet.
- **systemd**: System and Service Manager — a system and service manager for Linux operating systems.
- **initramfs**: Initial RAM Filesystem — a temporary root filesystem used during the boot process.
- **Ansible**: Automation Tool — a configuration management and application deployment tool.
- **Inventory**: List of managed hosts and their details.
- **Role**: A set of tasks and variables that can be reused across multiple playbooks.
- **Service**: A process that runs in the background and provides a specific function.
- **Drift**: The difference between the defined state and the detected state of a system.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:04 PM EST.*
