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

The `deploy-gpt-sovits.yml` playbook deploys a GPT-SoVITS text-to-speech backend. After container launch, it uses `ansible.builtin.wait_for` to block until port `9880` on `127.0.0.1` is open, with a 120-second timeout. This ensures downstream tasks don't fire before the service is actually listening.

### Appliance-Pi Package Management

`appliance-pi` runs Alpine Linux with `apk` as its package manager and OpenRC as its init system (no `systemd`, busybox userland). Playbooks targeting this node must use `community.general.apk` for package installation and `ansible.builtin.service` for service management — standard `apt`/`systemd` modules will not work.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure

```
inventories/sandbox/
├── hosts.yml          # all → children → sandbox / appliance
└── (host_vars/        # REMOVED — stale overrides caused silent failures)
```

The `hosts.yml` file defines groups. The `sandbox` group maps to `192.168.1.99` and the `appliance` group to `192.168.1.167`. Connection is explicitly SSH using the `id_ed25519_homelab` key. There are no `host_vars` overrides — they were removed after causing execution on the wrong machine.

### Pre-Flight Verification Pattern

Before running any new playbook against a target, the verified working pattern is:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH connectivity and correct host resolution. If this fails, the playbook will not run correctly — fix connectivity first.

### Port Bindings & Service Conflicts

| Port | Host | Status |
|---|---|---|
| `8080` | `sandbox-pi` | **Occupied** by `python3` service — do not bind containers here |
| `9880` | `sandbox-pi` | GPT-SoVITS backend — playbook waits for this port to open |

When deploying containers, always check for existing listeners on the target host before assigning port mappings.

### Hardware-Agnostic Playbook Design

Playbooks are written to survive hardware upgrades and node migrations without edits. They rely on:

- **Ansible facts** — `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices` for runtime hardware discovery.
- **Filesystem UUIDs/labels** — mount references use `UUID=...` rather than device paths like `/dev/sda1`.
- **Capability checks** — e.g., `command -v nvidia-smi` to detect GPU availability before enabling GPU-dependent tasks.

This means a playbook written for one Raspberry Pi will work on a different model or a completely different node, as long as the inventory and SSH layer are correct.

### Data Flow Summary

```
ai-master (control node)
  │
  ├── SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │                                   ├── Docker containers
  │                                   └── GPT-SoVITS :9880
  │
  └── SSH (id_ed25519_homelab) ──► appliance-pi (192.168.1.167)
                                      ├── apk packages
                                      └── OpenRC services
```

All Ansible execution originates from `ai-master`. The control node SSH-es into targets, escalates via passwordless `sudo`, and runs modules appropriate to each target's OS (Docker modules for `sandbox-pi`, `apk`/OpenRC modules for `appliance-pi`). No agent software runs on targets — Ansible is fully agentless over SSH.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:37 UTC.*
