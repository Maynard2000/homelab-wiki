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

The `deploy-gpt-sovits.yml` playbook deploys a GPT-SoVITS text-to-speech backend. After container launch, it uses `ansible.builtin.wait_for` to poll `127.0.0.1:9880` with a 120-second timeout, ensuring the service is actually listening before the play proceeds. This pattern prevents downstream tasks from failing against a not-yet-ready endpoint.

### Hardware-Aware Playbook Design

Playbooks are written to be **hardware-agnostic**. They rely on Ansible gathered facts (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels (`UUID=...`), and runtime capability checks (`command -v nvidia-smi`) rather than hardcoded hardware assumptions. This means playbooks survive drive swaps, node migrations, and hardware upgrades without manual edits.

---

## 3. How It Is Deployed & Wired Together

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

### Playbook Execution Flow

| Step | Mechanism | Detail |
|---|---|---|
| **1. Inventory load** | `-i hosts.yml` | Ansible parses the YAML group tree; resolves host IPs and connection variables. |
| **2. SSH transport** | `id_ed25519_homelab` | Control node authenticates to target via Ed25519 key; no password prompt. |
| **3. Privilege escalation** | Passwordless `sudo` | Tasks requiring root execute without interactive input. |
| **4. Module dispatch** | Built-in / community modules | `ansible.builtin.docker_container` for containers; `community.general.apk` for Alpine packages; `ansible.builtin.service` for OpenRC services. |
| **5. Readiness gate** | `ansible.builtin.wait_for` | Polls a host:port pair (e.g., `127.0.0.1:9880`) with a timeout before proceeding. |

### Platform-Specific Module Choices

| Target | Package Manager | Init System | Key Modules |
|---|---|---|---|
| `sandbox-pi` (ARM64 Linux) | System default | systemd | `ansible.builtin.docker_container`, `ansible.builtin.wait_for` |
| `appliance-pi` (Alpine) | `apk` | OpenRC (no systemd, busybox userland) | `community.general.apk`, `ansible.builtin.service` |

### Port & Conflict Awareness

Before binding container ports on `sandbox-pi`, verify no host service already occupies the target port. Documented conflict: `python3` on `0.0.0.0:8080` blocks Docker port mappings to host `8080`. The GPT-SoVITS backend uses port `9880` internally, which has no known conflict.

### Lessons-Driven Safeguards

The engineering log (`homelab-iac/docs/LESSONS.md`) codifies three standing rules:

1. **Always verify `ansible_connection` is SSH** (never `local`) before running playbooks against `192.168.1.99`.
2. **Always verify container images support `linux/arm64`** before deploying to `sandbox-pi`.
3. **Use `community.general.apk` and `ansible.builtin.service`** on `appliance-pi` — never assume `systemd` or `apt` availability.

These rules exist because each one maps to a real failure that was debugged and resolved. The inventory fix, the stale `host_vars` removal, and the port conflict discovery are all documented with root cause and verified fix so the same mistakes don't recur.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:21 AM EST.*
