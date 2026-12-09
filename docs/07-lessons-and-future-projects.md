# Lessons Learned & Future Roadmap

## Overview

This page documents engineering lessons captured during homelab container prototyping and deployment, along with the current state of future project planning. The lessons are maintained in `LESSONS.md` within the `homelab-iac` repository and serve as a persistent engineering log authored by Raphael on `ai-master`. The future projects file (`future-projects.md`) remains a placeholder awaiting content.

---

## Sandbox & Appliance Nodes

Two dedicated nodes form the testing and deployment pipeline for containerized services:

| Node | OS / Environment | Role |
|:---|:---|:---|
| `sandbox-pi` (`192.168.1.99`) | ARM64 Raspberry Pi | Container prototyping and staging |
| `appliance-pi` (`192.168.1.167`) | Alpine Linux (OpenRC, busybox) | Production-style appliance deployment |

**Key constraints:**

- `sandbox-pi` is ARM64 — every container image must support `linux/arm64`.
- `appliance-pi` runs Alpine Linux with `apk` and OpenRC — there is no `systemd`, and the userland is busybox-based. Ansible tasks targeting `appliance-pi` must use `community.general.apk` for package management and `ansible.builtin.service` for service control.
- Both nodes connect over passwordless SSH using the key `/home/maynard/.ssh/id_ed25519_homelab`.

---

## Lessons Learned Log

### 1. Inventory Connection Syntax (2026-11-30)

**Problem:** The inventory file at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` used play-level list syntax and had `ansible_connection: local` set. This caused Ansible to execute tasks locally on `ai-master` instead of SSH-ing to `sandbox-pi` at `192.168.1.99`.

**Fix:** The inventory was restructured into standard YAML hierarchy (`all → children → sandbox / appliance`) with SSH connections using `/home/maynard/.ssh/id_ed25519_homelab`.

**Verified pattern:** Always run `ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping` before running new staging playbooks.

---

### 2. Nginx Container Test & Reserved Port `8080` (2026-11-30)

**Problem:** Binding a container port `80` to host port `8080` on `sandbox-pi` failed with `address already in use` — an existing `python3` service already listens on `0.0.0.0:8080`. Additionally, `ansible.builtin.docker_container` is invalid (must use `community.docker.docker_container`), and Docker port mappings must follow `HOST:CONTAINER` syntax.

**Fix:** Switched sandbox staging port to `8088:80` and delegated the `ansible.builtin.uri` HTTP check to `localhost` (`ai-master`) to verify end-to-end LAN reachability.

**Verified pattern:**
- Avoid port `8080` on `192.168.1.99`.
- Use `community.docker.docker_container` (not `ansible.builtin`).
- Check `ss -tulpn` before assigning sandbox ports.
- Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

---

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** Even after fixing `hosts.yml`, a leftover `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` file with `ansible_connection: local` overrode `hosts.yml` and ran playbooks on `ai-master` (`192.168.1.102`) instead of the target node.

**Fix:** Removed the stale `host_vars` override and installed `/home/maynard/.ssh/id_ed25519_homelab.pub` onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker are now active on `192.168.1.99`.

**Verified pattern:** Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH and execute Docker/Ansible tasks cleanly.

---

## Quick Reference Rules

| Rule | Detail |
|:---|:---|
| ARM64 check | All images on `sandbox-pi` must support `linux/arm64` |
| Alpine packages | Use `community.general.apk` on `appliance-pi` |
| Alpine services | Use `ansible.builtin.service` (OpenRC, no systemd) |
| SSH key | `/home/maynard/.ssh/id_ed25519_homelab` |
| Inventory path | `/home/maynard/.hermes/inventories/sandbox/hosts.yml` |
| Reserved port | `8080` is in use on `sandbox-pi` — use `8088` instead |
| Docker module | `community.docker.docker_container` only |

---

## Future Roadmap

The `future-projects.md` file in the wiki repository remains a placeholder. No planned projects have been documented yet. This section will be populated as new initiatives are scoped and prioritized.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:18 PM EST.*
