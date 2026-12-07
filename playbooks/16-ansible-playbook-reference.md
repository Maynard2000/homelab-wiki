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

The `deploy-gpt-sovits.yml` playbook deploys a GPT-SoVITS (voice synthesis) backend container. After container launch, it uses `ansible.builtin.wait_for` to block until port `9880` on `127.0.0.1` is open, with a 120-second timeout. This ensures downstream tasks or health checks don't fire before the service is actually listening.

### Hardware-Aware Playbook Design

Playbooks are written to be **hardware-agnostic**. They rely on Ansible gathered facts (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) rather than hardcoded values. Filesystem references use UUIDs/labels (`UUID=...`) instead of device paths like `/dev/sda1`. Capability checks (e.g., `command -v nvidia-smi`) gate GPU-dependent tasks. This means playbooks survive hardware upgrades, drive swaps, and node migrations without edits.

---

## 3. How It Is Deployed & Wired Together

### Directory Layout

```
/home/maynard/.hermes/
├── inventories/
│   └── sandbox/
│       └── hosts.yml          # Inventory: all → children → sandbox / appliance
│       └── host_vars/         # (stale override removed; should remain empty)
├── playbooks/
│   └── deploy-gpt-sovits.yml  # Example: GPT-SoVITS container deployment
└── docs/
    └── LESSONS.md             # Engineering log of issues & fixes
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
          ansible_user: maynard
          ansible_ssh_private_key_file: /home/maynard/.ssh/id_ed25519_homelab
    appliance:
      hosts:
        appliance-pi:
          ansible_host: 192.168.1.167
          ansible_user: maynard
          ansible_ssh_private_key_file: /home/maynard/.ssh/id_ed25519_homelab
```

**Critical rule:** `ansible_connection` must resolve to `ssh` (the default when a private key is set). Never set it to `local` — doing so causes playbooks to execute on `ai-master` instead of the remote target.

### Pre-Flight Connectivity Check

Before running any new playbook, always verify SSH reachability:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms the inventory resolves correctly, SSH keys are accepted, and the target responds. If this fails, no playbook will succeed.

### Platform-Specific Package & Service Management

| Target | Package Manager | Init System | Ansible Modules |
|---|---|---|---|
| `sandbox-pi` | `apt` (Debian/ARM64) | systemd | `ansible.builtin.apt`, `ansible.builtin.systemd` |
| `appliance-pi` | `apk` (Alpine) | OpenRC | `community.general.apk`, `ansible.builtin.service` |

Playbooks targeting `appliance-pi` must use `community.general.apk` for package installation and `ansible.builtin.service` for service management — `systemd` modules will not work because Alpine uses OpenRC with busybox userland.

### Container Port Bindings & Conflict Avoidance

When deploying containers on `sandbox-pi`, always check for existing host-level listeners before assigning port mappings. Documented conflict:

| Host Port | Occupied By | Result |
|---|---|---|
| `8080` | `python3` service on `0.0.0.0:8080` | `address already in use` — container fails to start |
| `9880` | GPT-SoVITS backend | Available — used by `deploy-gpt-sovits.yml` |

### Data Flow Summary

```
ai-master (control node)
  │
  ├─ SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │                                 ├─ Docker containers
  │                                 ├─ GPT-SoVITS :9880
  │                                 └─ ARM64 image constraint
  │
  └─ SSH (id_ed25519_homelab) ──► appliance-pi (192.168.1.167)
                                    ├─ Alpine / OpenRC
                                    ├─ apk packages
                                    └─ Production services
```

### Key Lessons Encoded in Playbook Design

1. **Always verify `ansible_connection` is SSH** — never `local` — before running against `.99`.
2. **ARM64 image check** — every container image deployed to `sandbox-pi` must support `linux/arm64`.
3. **No stale `host_vars`** — the `host_vars/` directory under the inventory must not contain overrides that conflict with `hosts.yml`.
4. **Wait for ports** — use `ansible.builtin.wait_for` with explicit timeouts after container launches to prevent race conditions.
5. **Hardware-agnostic references** — use `ansible_facts`, UUIDs, and capability checks instead of hardcoded paths or device names.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:43 AM EST.*
