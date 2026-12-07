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

The `deploy-gpt-sovits.yml` playbook deploys a GPT-SoVITS text-to-speech backend. After container launch, it uses `ansible.builtin.wait_for` to confirm the service is listening on `127.0.0.1:9880` with a 120-second timeout — a readiness gate that prevents downstream tasks from firing before the backend is actually available.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure & Connection Flow

```
all
 └─ children
     ├─ sandbox   → sandbox-pi (192.168.1.99)
     └─ appliance → appliance-pi (192.168.1.167)
```

Every playbook invocation passes `-i /home/maynard/.hermes/inventories/sandbox/hosts.yml`. Ansible resolves the group, reads the host IP, and opens an SSH session using `/home/maynard/.ssh/id_ed25519_homelab`. The critical invariant: `ansible_connection` must always be `ssh` (never `local`) for remote targets. Before running any new playbook, the verified pre-flight check is:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

If this ping fails, the playbook will not run — this is a hard gate.

### Platform-Specific Module Selection

The two targets use different package managers and init systems, so playbooks must branch accordingly:

| Concern | `sandbox-pi` | `appliance-pi` |
|---|---|---|
| Package manager | Standard Linux (apt/dnf) | `apk` via `community.general.apk` |
| Init system | systemd | OpenRC via `ansible.builtin.service` |
| Container runtime | Docker (`ansible.builtin.docker_container`) | Docker (where applicable) |
| Architecture | ARM64 — images must support `linux/arm64` | ARM64 |

Playbooks targeting `appliance-pi` must never assume `systemd` units exist. Service management uses `ansible.builtin.service` which abstracts over OpenRC. Package installation uses `community.general.apk` rather than `apt` or `yum`.

### Hardware-Agnostic Playbook Design

Per the `lab-runner/SKILLS.md` guidelines, playbooks are written to survive hardware upgrades and node migrations without edits. This is achieved through:

- **`ansible_facts`** — runtime variables like `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, and `ansible_devices` are used instead of hardcoded values.
- **Filesystem UUIDs/labels** — mount points reference `UUID=...` rather than device paths like `/dev/sda1`.
- **Capability checks** — commands like `command -v nvidia-smi` gate GPU-dependent tasks, so playbooks skip gracefully on nodes without accelerators.

### Port Conflict Awareness

When deploying containers on `sandbox-pi`, port bindings must be checked against existing host listeners. The documented failure case: a `python3` service occupies `0.0.0.0:8080`, causing any container bound to host port `8080` to fail with `address already in use`. The GPT-SoVITS backend uses port `9880` to avoid this collision.

### Data Flow Summary

```
ai-master (control node)
  │
  ├─ reads hosts.yml inventory
  ├─ SSH → sandbox-pi:99 ──→ Docker containers (GPT-SoVITS :9880, etc.)
  └─ SSH → appliance-pi:167 ─→ apk packages, OpenRC services
```

All orchestration originates from `ai-master`. There is no agent on the targets — Ansible pushes tasks over SSH, executes them, and returns results. The `wait_for` module in `deploy-gpt-sovits.yml` is the only example of a readiness check in the current playbook catalog, confirming port `9880` is open before proceeding.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:47 PM EST.*
