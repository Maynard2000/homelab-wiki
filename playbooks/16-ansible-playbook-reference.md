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

The inventory file is the single source of truth for which hosts Ansible targets. It uses a proper YAML group structure rather than play-level list syntax. This prevents the critical misconfiguration where `ansible_connection: local` caused playbooks to execute on `ai-master` itself instead of SSH-ing to the intended remote node.

### SSH Connectivity Layer

Both `sandbox-pi` and `appliance-pi` accept passwordless SSH using the dedicated `id_ed25519_homelab` key. This is the transport layer every playbook relies on — if SSH fails, nothing runs.

### Docker Container Deployment

On `sandbox-pi`, containers are managed via `ansible.builtin.docker_container`. A known constraint: port bindings must avoid conflicts with existing host services (e.g., a `python3` service already occupies `0.0.0.0:8080`, so binding a container to host port `8080` will fail with `address already in use`).

### GPT-SoVITS Backend

The playbook `deploy-gpt-sovits.yml` deploys the GPT-SoVITS service and includes a `wait_for` task that blocks until the backend port `9880` is open on `127.0.0.1`, with a 120-second timeout. This ensures downstream tasks don't fire before the service is ready.

### Hardware-Aware Playbook Patterns

Playbooks are written to be **hardware-agnostic** by leveraging:

- `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`)
- Filesystem UUIDs/labels (`UUID=...`)
- Capability checks (`command -v nvidia-smi`)

This means playbooks survive hardware upgrades, drive swaps, and node migrations without manual edits.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure

```
/home/maynard/.hermes/inventories/sandbox/
├── hosts.yml          # all → children → sandbox / appliance
└── (no stale host_vars overrides)
```

> **Critical lesson:** A leftover `host_vars/sandbox-pi.yml` with `ansible_connection: local` silently overrode the inventory and caused playbooks to run on the wrong host. Always verify no stale `host_vars` files exist.

### Connectivity Verification (Pre-Flight)

Before running any new staging playbook, the verified working pattern is:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH reachability and correct connection parameters before any state-changing tasks execute.

### Playbook Execution Flow

| Step | Mechanism | Detail |
|---|---|---|
| 1 | Inventory load | `hosts.yml` parsed; groups `sandbox` and `appliance` resolved |
| 2 | SSH connection | `id_ed25519_homelab` authenticates to target node |
| 3 | Fact gathering | `ansible_facts` collected (interfaces, memory, devices) |
| 4 | Task execution | Playbook tasks run (Docker containers, package installs, service starts) |
| 5 | Readiness check | `wait_for` tasks confirm ports are open (e.g., `9880` for GPT-SoVITS) |

### Package Management Differences

| Node | Package Manager | Service Manager |
|---|---|---|
| `sandbox-pi` | Standard Linux (apt/dnf) | systemd |
| `appliance-pi` | `community.general.apk` | `ansible.builtin.service` (OpenRC) |

Playbooks targeting `appliance-pi` must use `apk` for package installation and OpenRC-compatible service modules — `systemd` units do not exist on Alpine.

### Port & Service Map

| Service | Port | Node | Notes |
|---|---|---|---|
| GPT-SoVITS backend | `9880` | sandbox-pi | `wait_for` with 120s timeout |
| Existing `python3` service | `8080` | sandbox-pi | Occupies host port; do not bind containers here |
| Nginx (test) | `8080` (host) | sandbox-pi | Failed due to conflict; requires alternate port |

### Data Flow Summary

```
ai-master (192.168.1.102)
  │
  ├── SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │                                   └── Docker containers, ARM64 images
  │
  └── SSH (id_ed25519_homelab) ──► appliance-pi (192.168.1.167)
                                      └── Alpine + OpenRC, apk packages
```

### Key Operational Rules

1. **Always verify `ansible_connection` is SSH** — never `local` — before running playbooks against remote nodes.
2. **Always verify container images support `linux/arm64`** for `sandbox-pi`.
3. **Search before reading** — use `grep_repo` to audit across multiple playbooks rather than reading files sequentially.
4. **No stale `host_vars`** — they silently override inventory settings and cause silent misrouting.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:08 UTC.*
