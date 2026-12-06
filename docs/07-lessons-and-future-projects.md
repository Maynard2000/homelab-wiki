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
- Delegated the `ansible.builtin.uri` HTTP check to `localhost` (`ai-master`) to verify end-to-end LAN reachability.

**Verified pattern:** Avoid port `8080` on `192.168.1.99`. Run `ss -tulpn` before assigning sandbox ports. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** Even after fixing `hosts.yml`, a leftover file at `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` containing `ansible_connection: local` silently overrode the inventory and caused playbooks to execute on `ai-master` (`192.168.1.102`) instead of `sandbox-pi`.

**Fix:** Removed the stale `host_vars` override and installed the public key `/home/maynard/.ssh/id_ed25519_homelab.pub` onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker access are now active on `sandbox-pi`.

**Verified pattern:** Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH and execute Docker/Ansible tasks cleanly.

---

## Quick Reference Rules

| Rule | Detail |
|:---|:---|
| ARM64 check | Always verify container images support `linux/arm64` before deploying to `sandbox-pi` |
| Alpine packages | Use `community.general.apk` (not `apt` or `yum`) on `appliance-pi` |
| Service control | Use `ansible.builtin.service` on `appliance-pi` (OpenRC, no `systemd`) |
| Inventory connection | Verify `ansible_connection` is SSH — never `local` — before running playbooks |
| Port 8080 | Reserved on `sandbox-pi` by a `python3` service; use `8088` or check with `ss -tulpn` |
| Docker module | Use `community.docker.docker_container`, not `ansible.builtin.docker_container` |
| Port mapping syntax | Docker port mappings follow `HOST:CONTAINER` order |
| Pre-flight ping | Run `ansible -i ... sandbox -m ping` before any new staging playbook |
| `host_vars` audit | Check for stale `host_vars/*.yml` files that can override inventory connection settings |

---

## Future Projects

The file `homelab-iac/docs/future-projects.md` currently exists as a placeholder with no content. It is reserved for documenting planned expansions and new services. As of the latest periodic review, no future project entries have been added.

---

## How It All Fits Together

The lessons in `LESSONS.md` are maintained directly in the `homelab-iac` Git repository on `ai-master`. The Ansible inventory at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` defines the `sandbox` and `appliance` child groups, each pointing to their respective Raspberry Pi nodes over SSH. Playbooks authored on `ai-master` are executed against these nodes using the `id_ed25519_homelab` key. The workflow is: prototype containers on `sandbox-pi`, validate them, then deploy to `appliance-pi` using Alpine-compatible Ansible tasks. Every lesson captured here prevents repeating the same misconfiguration — from inventory syntax errors to port collisions to stale variable overrides.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:42 UTC.*
