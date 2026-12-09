# Node Deep-Dive: sandbox

## Overview

`sandbox` is a dedicated staging and CI experimentation node in the homelab. It serves as a safe playground for prototyping containers, testing Ansible playbooks, and validating configurations before promoting them to production nodes like `appliance-pi`.

---

## Hardware & Identity

| Property | Value |
|----------|-------|
| Hostname | `sandbox` |
| IP Address | `192.168.1.99` |
| Model | Raspberry Pi 4 Model B Rev 1.5 |
| Architecture | aarch64 (ARM64) |
| CPU | Cortex-A72, 4 cores @ 1800 MHz |
| Network | eth0 @ 1000 Mb/s (`bcmgenet`) |
| Storage | 7.4G eMMC (`mmcblk0`) + 2G zram |
| OS Init | systemd (via Docker) |

**Key Constraint:** Always verify container images support `linux/arm64` before deploying here.

---

## Role in the Homelab

| Defined Role | Purpose |
|--------------|---------|
| `staging-worker` | Pre-production testing ground |
| `ci-sandbox` | CI/CD pipeline validation |

**Status:** Active, no drift detected.

---

## Installed Services

### Currently Running

| Service | Port | Status |
|---------|------|--------|
| Python3 HTTP | 8080 | Running (system) |
| Nginx (Docker) | 8088 | Deployed via Ansible |

### Nginx Container Details

The `sandbox_nginx.yml` playbook deploys:

- **Container Name:** `nginx_sandbox`
- **Image:** `nginx:alpine`
- **Port Mapping:** Host `8088` → Container `80`
- **Restart Policy:** `unless-stopped`

**Verification:** Playbook includes a health check that polls `http://192.168.1.99:8088` until HTTP 200 is returned (10 retries, 2s delay).

---

## Port Conflicts & Lessons Learned

⚠️ **Port 8080 is occupied** by an existing `python3` service on `sandbox-pi`. Do not bind containers to this port.

**Historical Issue (2026-11-30):**
- Attempted to bind container port 80 to host port 8080
- Failed with `address already in use`
- Resolution: Use port 8088 for Nginx instead

---

## Ansible Inventory Configuration

**Inventory Path:** `/home/maynard/.hermes/inventories/sandbox/hosts.yml`

**Critical Fix Applied:**
- ❌ **Before:** Used `ansible_connection: local` (risked local execution on `ai-master`)
- ✅ **After:** Standard YAML structure with SSH connection

**Correct Inventory Structure:**
```yaml
all:
  children:
    sandbox:
      hosts:
        sandbox-pi:
          ansible_host: 192.168.1.99
          ansible_connection: ssh
          ansible_user: maynard
          ansible_ssh_private_key_file: /home/maynard/.ssh/id_ed25519_homelab
```

**Pre-flight Check:**
```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

---

## Docker Setup

The `sandbox_nginx.yml` playbook ensures:

1. **Docker Installation:** `docker.io` package installed via `apt`
2. **User Permissions:** `maynard` added to `docker` group
3. **Service State:** Docker daemon started and enabled at boot

---

## Data Flow & Connectivity

```
┌─────────────────────────────────────────────────────────────┐
│  ai-master (192.168.1.x)                                    │
│  - Runs Ansible playbooks                                   │
│  - SSH → sandbox-pi:22                                      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  sandbox-pi (192.168.1.99)                                  │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Docker Engine                                       │   │
│  │  ┌───────────────────────────────────────────────┐  │   │
│  │  │  nginx_sandbox (nginx:alpine)                 │  │   │
│  │  │  - Container Port: 80                        │  │   │
│  │  │  - Host Port: 8088                           │  │   │
│  │  └───────────────────────────────────────────────┘  │   │
│  └─────────────────────────────────────────────────────┘   │
│  System Services:                                           │
│  - python3 HTTP server on :8080 (reserved)                 │
└─────────────────────────────────────────────────────────────┘
```

---

## Deployment Workflow

1. **Verify Inventory:** Run ping test to confirm SSH connectivity
2. **Execute Playbook:** `ansible-playbook -i <inventory> sandbox_nginx.yml`
3. **Automatic Verification:** Playbook polls until Nginx responds
4. **Report Status:** Final debug message confirms deployment

---

## Future Plans

No future services are currently defined for this node. It remains available for:
- New container experiments
- Ansible module testing
- Network configuration validation

---

## Quick Reference Commands

| Task | Command |
|------|---------|
| Ping test | `ansible -i <inv> sandbox -m ping` |
| Deploy Nginx | `ansible-playbook -i <inv> sandbox_nginx.yml` |
| Check containers | `ssh maynard@192.168.1.99 docker ps` |
| View logs | `ssh maynard@192.168.1.99 docker logs nginx_sandbox` |

---

*Last Updated: 2026-12-06 | Probed: 2026-12-06T08:53:32Z*

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:03 AM EST.*
