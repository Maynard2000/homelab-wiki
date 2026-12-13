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
| Memory (GB) | `${INVENTORY.worker-01.ram_gb}` |
| OS | `${INVENTORY.worker-01.os}` |
| Init System | `${INVENTORY.worker-01.init}` |
| Docker | `${INVENTORY.worker-01.docker}` |

### Network Configuration

`worker-01` is configured to boot over the network using PXE. It will receive its network configuration (IP address, gateway, DNS) from the DHCP server.

### Storage

Since `worker-01` is diskless, it relies on remote storage for any persistent data. This can be achieved using NFS, iSCSI, or any other network-attached storage solution.

### Services

Currently, `worker-01` does not have any defined or detected services. It is a bare compute resource.

### Roles

| Role | Description |
|---|---|
| diskless-alpine-worker | A minimal-footprint, stateless machine designed to execute workloads without persistent local storage. |
| seaweedfs-volume | A planned expansion into distributed object storage, providing a horizontally-scalable S3-compatible layer. |

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

`worker-01` does not have any defined services, so it does not require any specific ports.

### systemd

Since `worker-01` is a diskless node, it does not have any systemd services defined. However, if you were to add a service, you would create a systemd unit file and enable it using `systemctl enable <service-name>.service`.

### Playbooks

To deploy `worker-01`, you would use a playbook that configures the hardware, network, and storage. The playbook would also register the node in the homelab cluster.

Here is an example playbook:

```yaml
---
- name: Deploy worker-01
  hosts: worker-01
  become: yes
  tasks:
    - name: Install Alpine Linux
      ansible.builtin.package:
        name: alpine-base
        state: present

    - name: Configure network
      ansible.builtin.lineinfile:
        path: /etc/network/interfaces
        line: "auto eth0\niface eth0 inet dhcp"

    - name: Register node in homelab cluster
      ansible.builtin.shell:
        cmd: "homelab-register worker-01"
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **PXE (Preboot Execution Environment)**: A network boot protocol that allows a computer to boot from a network instead of a local disk.
- **RAM (Random Access Memory)**: A type of computer memory that can be read and written to in any order.
- **NFS (Network File System)**: A distributed file system protocol that allows a client to access files on a remote server as if they were on the local machine.
- **iSCSI (Internet Small Computer System Interface)**: A network-attached storage protocol that allows a storage device to be accessed over a network.
- **systemd**: A system and service manager for Linux operating systems.
- **Ansible**: An open-source automation tool that automates configuration management, application deployment, and task automation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:30 PM EST.*
