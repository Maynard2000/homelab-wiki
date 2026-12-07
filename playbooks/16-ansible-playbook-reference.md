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

The `deploy-gpt-sovits.yml` playbook deploys a GPT-SoVITS (voice synthesis) backend container. After container launch, it uses `ansible.builtin.wait_for` to poll `127.0.0.1:9880` with a 120-second timeout, ensuring the service is actually listening before the play proceeds. This is the canonical pattern for service-readiness gating in the homelab's playbooks.

### Hardware-Agnostic Playbook Design

Playbooks are written to survive hardware upgrades, drive swaps, and node migrations without edits. They rely on:

- **Ansible facts** — `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices` — for runtime hardware discovery.
- **Filesystem UUIDs/labels** — `UUID=...` references instead of device paths like `/dev/sda1`.
- **Capability checks** — e.g., `command -v nvidia-smi` to detect GPU availability before enabling GPU-dependent tasks.

A `hardware_inventory` and `discover_nodes` mechanism serves as the sole source of truth for live hardware specs, keeping playbooks decoupled from physical topology.

---

## 3. How It Is Deployed and Wired Together

### Inventory Structure

```
all
├── children
│   ├── sandbox        → sandbox-pi (192.168.1.99)
│   └── appliance      → appliance-pi (192.168.1.167)
```

The inventory lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. Every playbook invocation must pass `-i` pointing to this file. The verified pre-flight check before any new playbook run:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH connectivity and correct `ansible_connection` before any state-changing tasks execute.

### Platform-Specific Package & Service Management

| Target | Package Manager | Init System | Ansible Modules |
|---|---|---|---|
| `sandbox-pi` | `apt` (Debian/ARM64) | systemd | `ansible.builtin.apt`, `ansible.builtin.systemd` |
| `appliance-pi` | `apk` (Alpine) | OpenRC | `community.general.apk`, `ansible.builtin.service` |

`sandbox-pi` is ARM64 — all container images must support `linux/arm64`. `appliance-pi` runs busybox userland with no `systemd`, so service management uses OpenRC via `ansible.builtin.service`.

### Data Flow & Execution Path

1. **Control node** (`ai-master`) reads inventory from `hosts.yml`.
2. **SSH transport** — Ansible connects to each target using `/home/maynard/.ssh/id_ed25519_homelab`.
3. **Privilege escalation** — passwordless `sudo` allows tasks to run as root without prompts.
4. **Playbook execution** — tasks run on the remote node (never locally, unless explicitly targeted).
5. **Readiness gates** — `wait_for` modules confirm service ports are open before downstream tasks proceed.

### Known Port Conflicts on `sandbox-pi`

| Port | Occupied By | Impact |
|---|---|---|
| `8080` | `python3` service on `0.0.0.0:8080` | Container port bindings to host `8080` fail with `address already in use` |
| `9880` | GPT-SoVITS backend | Dedicated to voice synthesis; polled by `wait_for` during deploy |

### Investigation & Debugging Workflow

When auditing across multiple playbooks or source files, the established pattern is to **search before reading whole files** — use `grep_repo` first to extract matching lines and context rather than sequentially reading every file. This token-efficient approach prevents context budget exhaustion during multi-file investigations.

### Lessons Learned (Operational Guardrails)

| Date | Issue | Fix |
|---|---|---|
| 2026-11-30 | `hosts.yml` used play-level list syntax + `ansible_connection: local` | Converted to standard YAML `all → children` structure with SSH |
| 2026-11-30 | Stale `host_vars/sandbox-pi.yml` overrode `hosts.yml` | Removed stale override; re-deployed SSH key via `ssh-copy-id` |
| 2026-11-30 | Container port `8080` conflict on `sandbox-pi` | Identified `python3` service occupying port; must select alternate host port |

These guardrails are codified in `/homelab-iac/docs/LESSONS.md` and must be consulted before any new deployment to either target node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:28 AM EST.*
