# Node Deep-Dive: sandbox

## Overview

`sandbox` is a dedicated staging and CI experimentation node in the homelab. It serves as a safe playground for prototyping containers, testing Ansible playbooks, and validating configurations before promoting them to production nodes like `agx-orin` or `maynard-Z170N-Gaming-5`. Its defining feature is an **immutable root filesystem** backed by `overlayroot`—every reboot wipes all changes, making it ideal for disposable, reproducible experiments.

---

## Hardware & Identity

| Property | Value |
|----------|-------|
| Node | `sandbox` (`192.168.1.99`) |
| Model | Raspberry Pi 4 Model B Rev 1.5 |
| Architecture | aarch64 (ARM64) |
| CPU | Cortex-A72, 4 cores @ 1800 MHz |
| Network | eth0 @ 1000 Mb/s (`bcmgenet`) |
| Storage | 7.4G eMMC (`mmcblk0`) + zram0 |
| Probed | 2026-12-10T06:30:42Z |

**Key Constraint:** Always verify container images support `linux/arm64` before deploying here.

---

## Role in the Homelab

| Role | Purpose |
|------|---------|
| `staging-worker` | Pre-production testing ground |
| `ci-sandbox` | CI/CD pipeline validation |
| `immutable-debian-sandbox` | Disposable overlayroot node |

**Status:** Active, no drift detected. No services formally defined in `profile_infra.yaml`—this node operates as an ad-hoc experimentation target.

---

## Immutable Root

The `sandbox-immutable.yml` playbook configures the node's root filesystem as a **tmpfs overlay**, meaning all writes go to RAM and are discarded on reboot. This makes the node self-healing and ideal for testing.

**How it works:**

- **Package:** `overlayroot` (installed via apt)
- **Config:** `/etc/overlayroot.conf` sets `overlayroot="tmpfs:size=1536m"`
- **Initramfs:** Rebuilt with `update-initramfs -u` so the overlay hook activates at boot
- **Reset:** Simply reboot to discard all changes and return to the clean base image
- **Update base OS:** Run the playbook with `-e overlay_mode=disabled`, reboot, patch the base image, then re-enable

---

## Deployed Services & Playbooks

### Nginx Container (`sandbox_nginx.yml`)

A lightweight Nginx reverse-proxy container is deployed for testing web-serving configurations:

- **Image:** `nginx:alpine` (ARM64-compatible)
- **Port mapping:** Host `8088` → Container `80`
- **Container name:** `nginx_sandbox`
- **Restart policy:** `unless-stopped`
- **Verification:** Ansible waits for HTTP 200 on `http://192.168.1.99:8088` with up to 10 retries (2s delay)

The playbook also ensures Docker is installed (`docker.io`), adds user `maynard` to the `docker` group, and enables the Docker systemd service.

### No Persistent Services

Unlike production nodes (`agx-orin` runs Qdrant on `:6333`, raphael-rag on `:8002`, llama-server on `:8080`), `sandbox` has **zero formally defined services** in `profile_infra.yaml`. Everything deployed here is ephemeral by design.

---

## Ansible Inventory & Connection

From lessons learned:

- **Inventory path:** `~/homelab-iac/inventories/sandbox/hosts.yml`
- **Connection:** Must use `ansible_connection: ssh` (never `local`) when targeting `192.168.1.99`
- **User:** `maynard`
- **Privilege escalation:** `become: true` (sudo) for system-level tasks

---

## Data Flow & Wiring

```
[Operator Workstation]
        │
        │ SSH (port 22)
        ▼
[sandbox 192.168.1.99]
        │
        ├── overlayroot (tmpfs 1536m) — all writes ephemeral
        │
        ├── Docker Engine
        │       └── nginx_sandbox (:8088 → :80)
        │
        └── Ansible target (playbooks run FROM control node)
```

The sandbox is **never a source of truth**. It receives playbooks from the `homelab-iac` repo, executes them, and the results are validated before promotion to production nodes.

---

## Recent Git Activity

Recent commits touching sandbox-related tooling include:

- **Harness refactoring:** 4-phase state machine (PLAN→VALIDATE→EXECUTE→UPDATE_STATE)
- **Watchdog hardening:** 2-stage stall abort, ticket dedup, secret redaction
- **RAG sync:** OtterWiki included in `sync_rag`, Qdrant synced on every commit
- **Tool safety:** `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`

These changes affect the AI harness that orchestrates deployments *to* sandbox, not the node's own configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **CI** | Continuous Integration | Sandbox is the `ci-sandbox`—validates changes before production |
| **IaC** | Infrastructure as Code | All sandbox config lives in `homelab-iac` repo playbooks |
| **SSH** | Secure Shell | The only way Ansible connects to sandbox (`ansible_connection: ssh`) |
| **RAM** | Random-Access Memory | tmpfs overlay uses RAM; writes vanish on power loss |
| **eMMC** | Embedded MultiMediaCard | The 7.4G onboard flash storage (read-only base image) |
| **NUMA** | Non-Uniform Memory Access | Listed in CPU topology; Pi 4 has 2 NUMA nodes (0-3) |
| **HTTP** | HyperText Transfer Protocol | Nginx container verified via HTTP 200 response |
| **YAML** | YAML Ain't Markup Language | Config format for all playbooks and inventory files |
| **RAG** | Retrieval-Augmented Generation | Recent commits sync RAG data; sandbox tests these pipelines |
| **tmpfs** | Temporary File System | In-memory filesystem used by overlayroot for the writable layer |
| **initramfs** | Initial RAM Filesystem | Must be rebuilt after overlayroot config change so the hook loads at boot |
| **Drift** | Configuration Drift | Sandbox shows `drift: none`—defined state matches detected state |
| **SOP** | Standard Operating Procedure | Service bringup runbook applies to sandbox experiments |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:15 AM EST.*
