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

**Verified pattern:** Avoid port `8080` on `192.168.1.99`. Always run `ss -tulpn` before assigning sandbox ports. Verify HTTP endpoints from `ai-master` via `delegate_to: localhost`.

### 3. SSH Key & `host_vars` Precedence (2026-11-30)

**Problem:** Even after fixing `hosts.yml`, a leftover file at `/home/maynard/.hermes/inventories/sandbox/host_vars/sandbox-pi.yml` containing `ansible_connection: local` silently overrode the inventory and caused playbooks to execute on `ai-master` (`192.168.1.102`) instead of the intended target.

**Fix:** Removed the stale `host_vars` override and installed the public key `/home/maynard/.ssh/id_ed25519_homelab.pub` onto `maynard@192.168.1.99` via `ssh-copy-id`. Passwordless `sudo` and Docker access are now active on `sandbox-pi`.

**Verified pattern:** Both `sandbox-pi` (`192.168.1.99`) and `appliance-pi` (`192.168.1.167`) connect over passwordless SSH and execute Docker/Ansible tasks cleanly.

---

## Quick Reference Rules

These rules are distilled from the log entries and serve as a pre-flight checklist before any sandbox or appliance work:

| Rule | Detail |
|:---|:---|
| ARM64 images only | Every container image deployed to `sandbox-pi` must support `linux/arm64`. |
| Alpine package manager | Use `community.general.apk` on `appliance-pi` — never `apt` or `yum`. |
| No systemd on appliance | `appliance-pi` uses OpenRC; service control via `ansible.builtin.service`. |
| SSH connection, never local | Verify `ansible_connection` is set to `ssh` (not `local`) before running playbooks against `192.168.1.99`. |
| Port 8080 is taken | A `python3` service on `sandbox-pi` occupies `0.0.0.0:8080`. Use `8088` or another free port. |
| Docker module | Use `community.docker.docker_container` — `ansible.builtin.docker_container` does not exist. |
| Port mapping syntax | Docker port mappings follow `HOST:CONTAINER` order. |
| Pre-flight ping | Run `ansible -i .../hosts.yml sandbox -m ping` before any new playbook. |
| Check `host_vars` | Stale `host_vars` files override inventory settings — audit them when connections misbehave. |
| SSH key | All sandbox/appliance connections use `/home/maynard/.ssh/id_ed25519_homelab`. |

---

## Future Projects

The file `future-projects.md` in the `homelab-iac` repository currently contains only a placeholder heading with no content. It is reserved for documenting upcoming infrastructure initiatives, planned service deployments, and architectural expansions. No specific future projects have been recorded at this time.

---

## How It All Fits Together

The lessons and tooling form a tight feedback loop within the homelab's Git-first IaC workflow:

1. **Prototyping** happens on `sandbox-pi` (`192.168.1.99`), where containers are built, tested, and validated against ARM64 constraints.
2. **Ansible playbooks** in `~/homelab-iac` drive all provisioning. The inventory at `/home/maynard/.hermes/inventories/sandbox/hosts.yml` defines the `sandbox` and `appliance` host groups with SSH connections.
3. **Deployment to production** targets `appliance-pi` (`192.168.1.167`), which runs a minimal Alpine Linux environment with OpenRC init and busybox userland — no systemd, no Docker overhead.
4. **Lessons are logged** in `LESSONS.md` and committed to Git, creating a persistent, searchable engineering record that prevents repeat mistakes.
5. **Verification** is performed from `ai-master` (`192.168.1.102`), the control plane, using delegated HTTP checks and ping modules to confirm end-to-end reachability across the LAN.

This sandbox-to-appliance pipeline ensures that every containerized service is proven on ARM64 hardware before being promoted to the leaner production appliance, keeping the deployment cycle reproducible and low-risk.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 00:39 UTC.*
