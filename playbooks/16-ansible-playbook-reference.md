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

The `deploy-gpt-sovits.yml` playbook deploys the GPT-SoVITS text-to-speech backend as a container. After deployment, it uses `ansible.builtin.wait_for` to confirm the service is listening on `127.0.0.1:9880` with a 120-second timeout, ensuring the backend is ready before any downstream tasks proceed.

### Appliance-Pi Package & Service Management

Because `appliance-pi` runs Alpine Linux with OpenRC (no `systemd`, busybox userland), playbooks targeting it must use `community.general.apk` for package installation and `ansible.builtin.service` for service management — never `systemd` modules.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure

```
all
├── children
│   ├── sandbox        → sandbox-pi (192.168.1.99)
│   └── appliance      → appliance-pi (192.168.1.167)
```

All playbooks invoke this inventory explicitly:

```bash
ansible-playbook -i /home/maynard/.hermes/inventories/sandbox/hosts.yml <playbook>.yml
```

### Pre-Flight Connectivity Check

Before running any new playbook, the verified pattern is:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH transport is working and the target is reachable. If this fails, no playbook will succeed.

### Port & Service Map

| Service | Host | Port | Notes |
|---|---|---|---|
| GPT-SoVITS backend | `sandbox-pi` | `9880` | Wait-for check with 120s timeout |
| Nginx container (test) | `sandbox-pi` | `8080` (host) | **Blocked** — `python3` already binds `0.0.0.0:8080` |
| SSH | Both targets | `22` | Key: `id_ed25519_homelab` |

### Hardware-Agnostic Playbook Patterns

To survive hardware upgrades, drive swaps, and node migrations, playbooks are written to be hardware-agnostic using:

- **Ansible facts** — `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`
- **Filesystem UUIDs/labels** — `UUID=...` references instead of device paths like `/dev/sda1`
- **Capability checks** — e.g., `command -v nvidia-smi` to detect GPU availability at runtime

This approach means a single playbook can target any node without edits, as long as the inventory points to the correct host.

### Data Flow Summary

```
ai-master (control node)
  │
  ├── SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │       └── Docker containers (ARM64 images only)
  │       └── Port conflict awareness (8080 reserved)
  │
  └── SSH (id_ed25519_homelab) ──► appliance-pi (192.168.1.167)
          └── apk packages (community.general.apk)
          └── OpenRC services (ansible.builtin.service)
```

### Key Lessons Embedded in Workflow

| Lesson | Impact |
|---|---|
| Never use `ansible_connection: local` in inventory | Prevents accidental local execution on control node |
| Remove stale `host_vars/` overrides | They silently override `hosts.yml` group variables |
| Always verify ARM64 image support for `sandbox-pi` | x86-only images will fail to pull or run |
| Use `apk` + OpenRC modules on `appliance-pi` | `systemd` modules are incompatible with Alpine |
| Run ping module before new playbooks | Catches SSH/inventory issues before partial failures |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:36 UTC.*
