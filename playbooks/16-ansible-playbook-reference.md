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

The `deploy-gpt-sovits.yml` playbook deploys a GPT-SoVITS text-to-speech backend. After container launch, it uses `ansible.builtin.wait_for` to poll `127.0.0.1:9880` with a 120-second timeout, ensuring the service is actually listening before the play proceeds. This pattern prevents downstream tasks from firing before the backend is ready.

### Hardware-Aware Playbook Design

Playbooks are written to be **hardware-agnostic**. They rely on Ansible facts (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels (`UUID=...`), and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without edits. A `hardware_inventory` / `discover_nodes` mechanism serves as the sole source of truth for live hardware specs.

---

## 3. How It Is Deployed & Wired Together

### Inventory Structure

```
all
├── children
│   ├── sandbox        → sandbox-pi (192.168.1.99)
│   └── appliance      → appliance-pi (192.168.1.167)
```

The inventory lives at `/home/maynard/.hermes/inventories/sandbox/hosts.yml`. Every playbook invocation must pass `-i` pointing to this file. The `ansible_connection` variable must be `ssh` — never `local` — for remote targets.

### Pre-Flight Verification Pattern

Before running any new playbook, the verified working pattern is:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH connectivity and that the target resolves to the correct IP (not localhost). Skipping this step has historically caused playbooks to silently execute on `ai-master` instead of the intended node.

### Platform-Specific Module Choices

| Target | Package Manager | Init System | Ansible Modules |
|---|---|---|---|
| `sandbox-pi` | `apt` (ARM64 Linux) | systemd | `ansible.builtin.docker_container`, `ansible.builtin.wait_for` |
| `appliance-pi` | `apk` | OpenRC (no systemd, busybox) | `community.general.apk`, `ansible.builtin.service` |

Container images on `sandbox-pi` must support `linux/arm64` — x86-only images will fail to pull or run.

### Port Bindings & Conflict Avoidance

When deploying containers, host port bindings must be checked against existing services. Documented conflict: `sandbox-pi` has a `python3` process on `0.0.0.0:8080`, making host port `8080` unavailable. The GPT-SoVITS backend uses port `9880` internally, with `wait_for` confirming it is open post-deploy.

### Data Flow Summary

```
ai-master (control node)
  │
  ├── SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │       └── Docker containers, ARM64 workloads
  │
  └── SSH (id_ed25519_homelab) ──► appliance-pi (192.168.1.167)
          └── Alpine services via apk + OpenRC
```

All Ansible tasks flow from `ai-master` over SSH. There is no agent-based communication — Ansible is fully push-based. Privilege escalation uses passwordless `sudo` on both targets, so no `-K` (become password) flag is needed during playbook runs.

### Key Lessons Encoded

| Lesson | Root Cause | Fix |
|---|---|---|
| Playbooks ran on wrong host | `ansible_connection: local` in `hosts.yml` and stale `host_vars` | Converted to YAML group structure; removed `host_vars/sandbox-pi.yml` |
| Container port conflict | `python3` on `0.0.0.0:8080` | Use alternate host ports; check with `ss -tlnp` before binding |
| ARM64 image failures | x86-only images on Raspberry Pi | Always verify `linux/arm64` support before deploying |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:00 PM EST.*
