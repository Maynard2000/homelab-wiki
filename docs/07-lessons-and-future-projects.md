# Lessons Learned & Future Roadmap

## Overview

This page documents the engineering lessons captured during homelab container prototyping and deployment, along with the current state of future project planning. The lessons are maintained in `LESSONS.md` within the `homelab-iac` repository and serve as a persistent engineering log authored by Raphael on `ai-master`. The future projects file (`future-projects.md`) remains a placeholder awaiting content.

---

## Sandbox & Appliance Nodes

Two dedicated nodes form the testing and deployment pipeline for containerized services:

| Node | IP Address | OS / Environment | Role |
|:---|:---|:---|:---|
| `sandbox-pi` | `192.168.1.99` | ARM64 Raspberry Pi | Container prototyping and staging |
| `appliance-pi` | `192.168.1.167` | Alpine Linux (OpenRC, busybox) | Production-style appliance deployment |

**Key constraints:**

- `sandbox-pi` is ARM64, so every container image must support `linux/arm64`.
- `appliance-pi` runs Alpine Linux with `apk` and OpenRC — there is no `systemd`, and the userland is busybox-based. Ansible tasks targeting `appliance-pi` must use `community.general.apk` for package management and `ansible.builtin.service` for service control.
- Both nodes connect over passwordless SSH using the key `/home/maynard/.ssh/id_ed25519_homelab`.

---

## Lessons Learned Log

### 1. Inventory Connection Syntax (2026-11-30)

**Problem:** The inventory file at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` used play-level list syntax and had `ansible_connection: local` set. This caused Ansible to execute tasks locally on `ai-master` instead of SSH-ing to `sandbox-pi` at `192.168.1.99`.

**Fix:** The inventory was restructured into standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connections using the key `/home/maynard/.ssh/id_ed25519_homelab`.

**Verified pattern:** Always run a ping check before executing new playbooks:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

### 2. Reserved Port 8080 & Docker Module (2026-11-30)

**Problem:** Binding a container's port `80` to host port `8080` on `sandbox-pi` failed with `address already in use`. A pre-existing `python3` service was already listening on `0.0.0.0:8080`. Additionally, the playbook used `ansible.builtin.docker_container`, which is not a valid module.

**Fix:**

- Switched the sandbox staging port to `8088:80`.
- Replaced the module with `community.docker.docker_container`.
- Delegated the `ansible.builtin.uri` HTTP check to `localhost` (`ai-master`) to verify end-to-end LAN reachability after container deployment.

**Verified pattern:** Avoid port `8080` on `192.168.1.99`. Run `ss -tulpn` before assigning sandbox ports. Use `community.docker.docker_container` (not `ansible.builtin`). Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** Even after fixing `hosts.yml`, a leftover file at `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` containing `ansible_connection: local` silently overrode the inventory and caused playbooks to execute on `ai-master` (`192.168.1.102`) instead of the intended target.

**Fix:** Removed the stale `host_vars` override and installed the public key `/home/maynard/.ssh/id_ed25519_homelab.pub` onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker access are now active on `sandbox-pi`.

**Verified pattern:** Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH and execute Docker/Ansible tasks cleanly. Always audit `host_vars/` directories for stale overrides that can shadow inventory-level connection settings.

---

## Quick Reference Rules

These rules are distilled from the log entries above and serve as a pre-flight checklist before any sandbox or appliance work:

| Rule | Detail |
|:---|:---|
| ARM64 check | Every container image must support `linux/arm64` for `sandbox-pi` |
| Alpine package manager | Use `community.general.apk` on `appliance-pi` — never `apt` or `yum` |
| Alpine service control | Use `ansible.builtin.service` with OpenRC — no `systemd` units exist |
| Inventory connection | Always verify `ansible_connection` is `ssh` (never `local`) before running playbooks |
| Port 8080 | Reserved on `192.168.1.99` by a `python3` service — use `8088` or higher |
| Docker module | Use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist |
| SSH key | `/home/maynard/.ssh/id_ed25519_homelab` is the canonical key for both sandbox and appliance nodes |
| Pre-flight ping | Run `ansible -i .../hosts.yml sandbox -m ping` before every new playbook execution |
| Port audit | Run `ss -tulpn` on `sandbox-pi` before assigning new host port mappings |
| `host_vars` audit | Check for stale `host_vars/*.yml` files that override inventory connection settings |

---

## Future Projects

The file `future-projects.md` in the `homelab-iac` repository currently contains only a placeholder heading with no content. It is reserved for documenting upcoming infrastructure initiatives, planned service deployments, and architectural expansions. No specific future projects have been recorded at this time.

---

## How the Pieces Wire Together

The deployment pipeline follows a clear data flow from control plane to edge:

1. **Control Plane (`ai-master`):** All Ansible playbooks and inventory files live under `~/homelab-iac` and `/home/maynard/.hermes/inventories/sandbox/`. Playbooks are authored, reviewed, and committed to Git before execution. The inventory hierarchy (`all → children → sandbox / appliance`) defines which hosts Ansible targets and how it connects (SSH via `id_ed25519_homelab`).

2. **Staging (`sandbox-pi` at `192.168.1.99`):** Containers are prototyped and tested here first. Docker is installed and accessible via passwordless `sudo`. Port mappings are assigned after auditing existing listeners with `ss -tulpn`. The `community.docker.docker_container` module manages container lifecycle. HTTP verification is delegated back to `ai-master` using `delegate_to: localhost` with `ansible.builtin.uri`.

3. **Production (`appliance-pi` at `192.168.1.167`):** Once a container or service is validated on `sandbox-pi`, it is deployed to `appliance-pi`. This node runs Alpine Linux with OpenRC init and busybox userland — no `systemd`. Package management uses `community.general.apk`, and service control uses `ansible.builtin.service`.

4. **Git as Source of Truth:** The `LESSONS.md` file in `homelab-iac` is the persistent engineering log. Every mistake, root cause, fix, and verified pattern is recorded here. The `future-projects.md` file sits alongside it, ready to capture planned work. Both files are version-controlled and committed before any playbook execution, maintaining the Git-first IaC philosophy that governs the entire homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:54 PM EST.*
