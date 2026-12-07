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

The `deploy-gpt-sovits.yml` playbook deploys a GPT-SoVITS text-to-speech backend. After container launch, it uses `ansible.builtin.wait_for` to poll `127.0.0.1:9880` with a 120-second timeout, ensuring the service is actually listening before the play proceeds. This pattern prevents downstream tasks from failing against a not-yet-ready service.

### Appliance-Pi Package Management

`appliance-pi` runs Alpine Linux with `apk` as its package manager and OpenRC as its init system (no `systemd`). Playbooks targeting this node must use `community.general.apk` for package installation and `ansible.builtin.service` for service management. Standard `apt`/`systemd` modules will not work here.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure

```
all
├── children
│   ├── sandbox
│   │   └── sandbox-pi (192.168.1.99)
│   └── appliance
│       └── appliance-pi (192.168.1.167)
```

The inventory lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. Every playbook invocation must pass `-i` pointing to this file. The `ansible_connection` variable must resolve to `ssh` — never `local`. Before running any new playbook, the verified pre-flight check is:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH reachability and correct connection mode in one command.

### Hardware-Agnostic Playbook Patterns

Playbooks are written to survive hardware swaps and node migrations without edits. They rely on:

| Technique | Example |
|---|---|
| `ansible_facts` | `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices` |
| Filesystem UUIDs/labels | `UUID=...` in mount references |
| Capability checks | `command -v nvidia-smi` to detect GPU presence |

A `hardware_inventory` and `discover_nodes` process serves as the sole source of truth for live hardware specs, keeping playbooks decoupled from physical topology.

### Data Flow & Port Map

| Service | Node | Port | Protocol | Notes |
|---|---|---|---|---|
| SSH | `sandbox-pi` | 22 | TCP | Key: `id_ed25519_homelab` |
| SSH | `appliance-pi` | 22 | TCP | Key: `id_ed25519_homelab` |
| GPT-SoVITS backend | `sandbox-pi` | 9880 | TCP | Waited on via `wait_for` module |
| Host `python3` service | `sandbox-pi` | 8080 | TCP | Pre-existing; blocks container port binding |

### Key Lessons & Pitfalls

1. **Stale `host_vars` overrides** — A leftover `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently overrode the corrected `hosts.yml`, causing playbooks to run on `ai-master` instead of the target. Always audit `host_vars/` directories after inventory changes.
2. **Port conflicts on `sandbox-pi`** — The host already runs a `python3` service on `0.0.0.0:8080`. Any container attempting to bind host port `8080` will fail. Choose an alternative port or stop the conflicting service first.
3. **ARM64 image compatibility** — `sandbox-pi` is ARM64. Always verify that container images support `linux/arm64` before deployment; x86-only images will fail to pull or run.
4. **Alpine vs. Debian module differences** — `appliance-pi` uses `apk` + OpenRC. Playbooks must use `community.general.apk` and `ansible.builtin.service` — never `apt` or `systemd` modules.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:08 PM EST.*
