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

The `deploy-gpt-sovits.yml` playbook deploys the GPT-SoVITS text-to-speech backend as a container on `sandbox-pi`. After container launch, the playbook uses `ansible.builtin.wait_for` to poll `127.0.0.1:9880` with a 120-second timeout, ensuring the service is fully listening before any downstream tasks proceed. This port (`9880`) is the backend's API endpoint.

### Hardware-Agnostic Playbook Design

Playbooks are written to survive hardware upgrades, drive swaps, and node migrations without manual edits. They rely on:

- **Ansible facts** — `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices` — gathered at runtime rather than hardcoded.
- **Filesystem UUIDs/labels** — mount references use `UUID=...` instead of device paths like `/dev/sda1`.
- **Capability checks** — e.g., `command -v nvidia-smi` to detect GPU availability before enabling GPU-dependent tasks.

### Platform-Specific Package & Service Management

| Target | Package Manager | Init System | Ansible Modules |
|---|---|---|---|
| `sandbox-pi` | `apt` (Debian/ARM64) | `systemd` | `ansible.builtin.apt`, `ansible.builtin.systemd` |
| `appliance-pi` | `apk` (Alpine) | `OpenRC` | `community.general.apk`, `ansible.builtin.service` |

This distinction matters: using `systemd` modules against `appliance-pi` will fail because Alpine uses OpenRC and busybox userland. Playbooks must branch or use the correct module per node group.

---

## 3. How It Is Deployed & Wired Together

### Directory Layout

```
/home/maynard/.hermes/
├── inventories/
│   └── sandbox/
│       └── hosts.yml          # Inventory: all → children → sandbox / appliance
├── playbooks/
│   └── deploy-gpt-sovits.yml  # Example: GPT-SoVITS container deployment
└── ...
/home/maynard/.ssh/
└── id_ed25519_homelab         # SSH key for passwordless access to both nodes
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

No `host_vars/` overrides exist — they were removed after causing silent `ansible_connection: local` regressions.

### Pre-Flight Connectivity Check

Before running any playbook, the verified pattern is:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

This confirms SSH transport works and the target responds before any state-changing tasks execute.

### Data Flow Summary

```
ai-master (control node)
  │
  ├── SSH (id_ed25519_homelab) ──► sandbox-pi (192.168.1.99)
  │       └── Docker containers (e.g., GPT-SoVITS on :9880)
  │
  └── SSH (id_ed25519_homelab) ──► appliance-pi (192.168.1.167)
          └── Alpine services (OpenRC-managed)
```

### Key Ports in Use

| Port | Host | Service | Notes |
|---|---|---|---|
| `8080` | `sandbox-pi` | `python3` (existing) | Reserved — do not bind containers here |
| `9880` | `sandbox-pi` | GPT-SoVITS backend | Polled by `wait_for` with 120s timeout |

### Lessons Encoded as Guardrails

The `LESSONS.md` log serves as a persistent engineering record. Key rules extracted:

1. **Never use `ansible_connection: local`** in inventory or `host_vars` for remote targets.
2. **Always verify ARM64 image support** before deploying containers on `sandbox-pi`.
3. **Use `community.general.apk` and `ansible.builtin.service`** on `appliance-pi` — never `systemd` modules.
4. **Run `ansible -m ping`** before every new playbook execution against staging.
5. **Search before reading** — use `grep_repo` for multi-file audits to stay within context budget.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:01 AM EST.*
