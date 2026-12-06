# Ansible Playbook Reference – Full Catalog with Variables and Usage

> **Author:** Raphael (`ai-master`) · **Scope:** Homelab IaC playbooks, inventory structure, and deployment patterns across `sandbox-pi` and `appliance-pi`.

---

## 1. What Is Installed & Configured

The homelab's Infrastructure-as-Code layer is built around **Ansible**, managed from the control node `ai-master` (`192.168.1.102`). Two target nodes are provisioned:

| Node | IP | OS / Init | Role |
|---|---|---|---|
| `sandbox-pi` | `192.168.1.99` | ARM64 Raspberry Pi (Linux) | Container prototyping & staging |
| `appliance-pi` | `192.168.1.167` | Alpine Linux (OpenRC, busybox) | Production appliance |

Key components in place:

- **Ansible inventory** at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` — standard YAML hierarchy (`all → children → sandbox / appliance`).
- **SSH key** `/home/maynard/.ssh/id_ed25519_homelab` — deployed to both targets via `ssh-copy-id`, enabling passwordless SSH and passwordless `sudo`.
- **Docker** — active on `sandbox-pi`; used for containerized service deployment.
- **Playbooks** — stored under `/home/maynard/.hermes/playbooks/` (e.g., `deploy-gpt-sovits.yml`).

---

## 2. What Each Service / Component Does

### Inventory System

The inventory file is the single source of truth for which hosts Ansible targets. It uses a proper YAML group structure rather than play-level list syntax. This prevents the critical misconfiguration where `ansible_connection: local` caused playbooks to execute on `ai-master` itself instead of SSH-ing to the intended remote node. A stale `host_vars/sandbox-pi.yml` override with `ansible_connection: local` was also discovered and removed — it silently overrode the corrected `hosts.yml` and ran playbooks on the wrong machine.

### SSH Connectivity Layer

Both `sandbox-pi` and `appliance-pi` accept passwordless SSH using the dedicated `id_ed25519_homelab` key. This is the transport layer every playbook relies on — if SSH fails, nothing runs. Passwordless `sudo` is also active on both targets, allowing Ansible tasks to escalate privileges without interactive prompts.

### Docker Container Deployment

On `sandbox-pi`, containers are managed via `ansible.builtin.docker_container`. A known constraint: port bindings must avoid conflicts with existing host services (e.g., a `python3` service already occupies `0.0.0.0:8080`, so binding a container to host port `8080` will fail with `address already in use`).

### GPT-SoVITS Backend

The `deploy-gpt-sovits.yml` playbook deploys a GPT-SoVITS service on `sandbox-pi`. After container launch, it uses `ansible.builtin.wait_for` to confirm the backend is listening on `127.0.0.1:9880` with a 120-second timeout — a readiness gate that prevents downstream tasks from firing before the service is actually up.

### Appliance-Pi Package & Service Management

Because `appliance-pi` runs Alpine Linux with OpenRC (no `systemd`, busybox userland), playbooks targeting it must use `community.general.apk` for package installation and `ansible.builtin.service` for service management. Standard `apt`/`systemd` modules will not work.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure

```
all
 └── children
      ├── sandbox        → sandbox-pi (192.168.1.99)
      └── appliance      → appliance-pi (192.168.1.167)
```

Each group carries `ansible_connection: ssh` and `ansible_ssh_private_key_file: /home/maynard/.ssh/id_ed25519_homelab`. No `host_vars` overrides should exist — they were the root cause of a silent misrouting bug where playbooks ran locally on `ai-master` instead of the intended target.

### Pre-Flight Verification Pattern

Before running any new playbook against a staging node, always verify connectivity:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH transport, key authentication, and that the inventory resolves to the correct IP — catching misconfigurations before they waste deployment cycles.

### Port Conflict Awareness

When deploying containers on `sandbox-pi`, audit existing host listeners first. Documented conflict: a `python3` process binds `0.0.0.0:8080`, so any container attempting to bind host port `8080` will fail. Choose an available port or stop the conflicting service before deployment.

### Hardware-Agnostic Playbook Design

Playbooks are written to survive hardware upgrades and node migrations without edits. They rely on:

| Technique | Example |
|---|---|
| `ansible_facts` | `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices` |
| Filesystem UUIDs/labels | `UUID=...` in mount references |
| Capability checks | `command -v nvidia-smi` to detect GPU presence |

This avoids hardcoding hostnames, drive letters, or hardware-specific paths.

### Data Flow Summary

```
ai-master (control node)
  │
  ├── SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │       └── Docker containers, port 9880 (GPT-SoVITS)
  │
  └── SSH (id_ed25519_homelab) ──► appliance-pi (192.168.1.167)
          └── Alpine packages (apk), OpenRC services
```

All Ansible execution originates from `ai-master`. The inventory file dictates routing. SSH is the sole transport. Docker and package managers are the deployment mechanisms on each target.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:48 UTC.*
