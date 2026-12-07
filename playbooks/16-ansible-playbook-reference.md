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

The `deploy-gpt-sovits.yml` playbook deploys a GPT-SoVITS TTS backend container. After launching the container, it uses `ansible.builtin.wait_for` to poll `127.0.0.1:9880` with a 120-second timeout, ensuring the service is actually listening before the play proceeds. This pattern prevents downstream tasks from firing against a not-yet-ready service.

### Appliance-Pi Package Management

`appliance-pi` runs Alpine Linux with OpenRC (no `systemd`) and a busybox userland. Playbooks targeting this node use `community.general.apk` for package installation and `ansible.builtin.service` for service management — the correct modules for OpenRC-based systems.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure

```
all
 └── children
      ├── sandbox    → sandbox-pi (192.168.1.99)
      └── appliance  → appliance-pi (192.168.1.167)
```

The inventory lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. Every playbook invocation must pass `-i` pointing to this file. The `ansible_connection` variable must be set to `ssh` (the default when a remote host is defined) — never `local`.

### Pre-Flight Verification Pattern

Before running any new playbook against a target, the verified working pattern is:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH connectivity, correct host resolution, and that no stale `host_vars` overrides are redirecting execution to the wrong machine.

### Playbook Execution Flow

1. **Control node** (`ai-master`) reads the inventory and resolves the target host.
2. **SSH transport** connects to the target using `/home/maynard/.ssh/id_ed25519_homelab`.
3. **Tasks execute** on the remote node with passwordless `sudo` for privilege escalation.
4. **Service readiness** is confirmed via `wait_for` tasks (e.g., port polling) before dependent tasks run.

### Hardware-Agnostic Playbook Design

Playbooks are written to survive hardware upgrades and node migrations without edits. They rely on:

| Technique | Purpose |
|---|---|
| `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) | Dynamic hardware discovery at runtime |
| Filesystem UUIDs/labels (`UUID=...`) | Stable mount references regardless of device naming |
| Capability checks (`command -v nvidia-smi`) | Conditional task execution based on available hardware |

### Port Conflict Awareness

When deploying containers on `sandbox-pi`, always verify that the desired host port is not already bound. The documented failure case: a `python3` service on `0.0.0.0:8080` blocked container port mapping to host `8080`. The GPT-SoVITS backend uses port `9880` to avoid this conflict.

### Platform-Specific Module Selection

| Target | Init System | Package Module | Service Module |
|---|---|---|---|
| `sandbox-pi` | systemd (ARM64 Linux) | `ansible.builtin.package` / `apt` | `ansible.builtin.systemd` |
| `appliance-pi` | OpenRC (Alpine) | `community.general.apk` | `ansible.builtin.service` |

This distinction is critical — using `systemd` modules on `appliance-pi` will fail because systemd is not present. The inventory group structure (`sandbox` vs. `appliance`) allows playbooks to branch on group membership and apply the correct modules per node.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:35 AM EST.*
