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

**Verified pattern:** Always run `ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping` before executing new staging playbooks.

---

### 2. Nginx Container Test & Reserved Port 8080 (2026-11-30)

**Problem:** Binding a container port `80` to host port `8080` on `sandbox-pi` failed with `address already in use` — an existing `python3` service already listens on `0.0.0.0:8080`. Additionally, `ansible.builtin.docker_container` was used (invalid module).

**Fix:**
- Switched sandbox staging port to `8088:80`.
- Replaced `ansible.builtin.docker_container` with `community.docker.docker_container`.
- Delegated the `ansible.builtin.uri` HTTP check to `localhost` (`ai-master`) to verify end-to-end LAN reachability.

**Verified pattern:** Avoid port `8080` on `192.168.1.99`. Run `ss -tulpn` before assigning sandbox ports. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

---

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** A leftover `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` file containing `ansible_connection: local` overrode the corrected `hosts.yml`, causing playbooks to run on `ai-master` (`192.168.1.102`) instead of the target node.

**Fix:** Removed the stale `host_vars` override and installed the public key `/home/maynard/.ssh/id_ed25519_homelab.pub` onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker are now active on `192.168.1.99`.

**Verified pattern:** Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH and execute Docker/Ansible tasks cleanly.

---

## Quick Reference Rules

| Rule | Detail |
|:---|:---|
| ARM64 check | All images on `sandbox-pi` must support `linux/arm64` |
| Alpine packages | Use `community.general.apk` on `appliance-pi` |
| Alpine services | Use `ansible.builtin.service` (OpenRC) |
| Connection type | Always SSH — never `local` for remote nodes |
| Port 8080 | Reserved on `sandbox-pi` — use `8088` instead |
| Docker module | Use `community.docker.docker_container` |

---

## Future Projects

The file `future-projects.md` in `wiki.home` remains a placeholder with no content yet. It is reserved for documenting upcoming homelab initiatives, planned service deployments, and infrastructure improvements.

---

## Service Bringup SOP (Reference)

When deploying new services to any homelab node, follow the standard operating procedure:

1. **Select node** based on resource requirements (CPU, RAM, GPU).
2. **Verify memory/VRAM budget** and port availability on the target.
3. **Prepare directory** on the node (e.g., `/opt/<service>`).
4. **Deploy and configure** using Ansible playbooks from `homelab-iac`.
5. **Validate** connectivity and service health from `ai-master`.

Available nodes for deployment include: `pihole`, `maynard-ThinkPad-P53`, `sandbox`, `ai-master`, `maynard-Z170N-Gaming-5`, `agx-orin`, `appliance`, and `pi4-worker-01`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:00 PM EST.*
