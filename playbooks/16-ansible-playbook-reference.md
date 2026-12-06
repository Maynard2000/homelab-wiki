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

The playbook `deploy-gpt-sovits.yml` deploys the GPT-SoVITS service and includes a `wait_for` task that blocks until the backend port `9880` is open on `127.0.0.1`, with a 120-second timeout. This ensures downstream tasks don't fire before the service is ready.

### Hardware-Aware Playbook Patterns

Playbooks are written to be hardware-agnostic. They rely on Ansible `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels (`UUID=...`), and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades, drive swaps, and node migrations without edits. The `hardware_inventory` and `discover_nodes` modules serve as the sole source of truth for live hardware specs.

### Appliance-Pi Package Management

Because `appliance-pi` runs Alpine Linux with OpenRC (no `systemd`, busybox userland), playbooks targeting it use `community.general.apk` for package installation and `ansible.builtin.service` for service management — never `systemd` modules.

---

## 3. How It Is Deployed & Wired Together

### Directory Layout

```
/home/maynard/.hermes/
├── inventories/
│   └── sandbox/
│       ├── hosts.yml              # Inventory: all → children → sandbox / appliance
│       └── host_vars/             # (stale override removed; keep empty or absent)
├── playbooks/
│   └── deploy-gpt-sovits.yml      # Example: GPT-SoVITS container deployment
└── ...
/home/maynard/.ssh/
└── id_ed25519_homelab             # SSH key deployed to both targets
```

### Inventory Structure (`hosts.yml`)

The inventory uses standard YAML group syntax:

```yaml
all:
  children:
    sandbox:
      hosts:
        sandbox-pi:
          ansible_host: 192.168.1.99
    appliance:
      hosts:
        appliance-pi:
          ansible_host: 192.168.1.167
```

All connections use SSH (never `local`). The `ansible_connection` variable must always resolve to `ssh` — verified before every playbook run.

### Pre-Flight Verification

Before executing any new staging playbook, the verified working pattern is:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH connectivity and correct connection mode before any destructive or state-changing tasks fire.

### Port & Service Constraints

| Host | Port | Status | Notes |
|---|---|---|---|
| `sandbox-pi` | `8080` | **Occupied** by `python3` service | Do not bind containers here |
| `sandbox-pi` | `9880` | GPT-SoVITS backend | `wait_for` task blocks until open (120s timeout) |

### Platform-Specific Module Usage

| Target | Package Manager | Init System | Ansible Modules |
|---|---|---|---|
| `sandbox-pi` | (apt/dpkg — standard Linux) | systemd | `ansible.builtin.docker_container`, `ansible.builtin.systemd` |
| `appliance-pi` | `apk` | OpenRC | `community.general.apk`, `ansible.builtin.service` |

### Data Flow Summary

1. **Control node** (`ai-master`) reads inventory from `hosts.yml`.
2. **SSH transport** established via `id_ed25519_homelab` key to target node.
3. **Playbook tasks** execute remotely — package installs, container deployments, service starts.
4. **`wait_for` tasks** (e.g., port `9880`) block until services are ready before proceeding.
5. **Hardware facts** are gathered at runtime via `ansible_facts`, keeping playbooks portable across hardware changes.

### Lessons Encoded

The `LESSONS.md` log at `/home/maynard/.hermes/inventories/sandbox/` captures every misconfiguration and fix. Key rules enforced:

- **Never** use `ansible_connection: local` in inventory or `host_vars` for remote targets.
- **Always** verify container images support `linux/arm64` before deploying to `sandbox-pi`.
- **Always** check for port conflicts on `sandbox-pi` before binding container ports.
- **Always** run the ping check before new playbooks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:17 UTC.*
