# Service Deep-Dive: OtterWiki

## 1. What Is Installed and Configured

OtterWiki is a lightweight, self-hosted Markdown wiki running as a Docker container on the **orin-nano** node. It serves the homelab's internal knowledge base at `http://wiki.home` on port **8080**. The entire stack is managed through the Ansible playbook `otterwiki.yml` in the `homelab-iac` repository and uses a bind-mounted directory for persistent data storage.

| Attribute | Value |
|---|---|
| **Service** | OtterWiki (`redimp/otterwiki:2`) |
| **Host node** | `orin-nano` |
| **URL** | `http://wiki.home` |
| **Port** | 8080 (host) → 80 (container) |
| **Data directory** | `/opt/otterwiki/app-data` |
| **Compose file** | `/opt/otterwiki/docker-compose.yml` |
| **Ansible playbook** | `homelab-iac/playbooks/otterwiki.yml` |
| **Container user/group** | UID 1000 / GID 1000 (`maynard`) |
| **Directory permissions** | `2775` (setgid, owner+group rwx) |
| **Restart policy** | `unless-stopped` |
| **Timezone** | `America/New_York` |

---

## 2. What Each Component Does in Plain English

### OtterWiki Container

OtterWiki is a Markdown-based wiki engine. It stores all pages as files in a Git-backed repository inside the container at `/app-data/repository`. When you write or edit a page through the web UI (or via the `wiki_write` tool), changes are auto-committed to that repository. This gives you version history, easy backups, and human-readable content on disk.

### Docker Compose Stack

The `docker-compose.yml` defines a single service called `otterwiki`. It pulls the `redimp/otterwiki:2` image, maps host port 8080 to the container's internal port 80, and bind-mounts `/opt/otterwiki/app-data` from the host into `/app-data` inside the container. The container is set to `restart: unless-stopped`, so Docker will bring it back after a reboot or crash without manual intervention.

### Ansible Playbook (`otterwiki.yml`)

The playbook targets the `orin-nano` host group and performs these steps in order:

- **Install `docker-compose-v2`** via apt (cached for 1 hour).
- **Create directories** `/opt/otterwiki` and `/opt/otterwiki/app-data` owned by `maynard` with mode `2775`.
- **Deploy the compose file** to `/opt/otterwiki/docker-compose.yml` (mode `0664`).
- **Ensure Docker is enabled and running** via systemd.
- **Bring the stack up** with `docker compose up -d --remove-orphans`.
- **Enforce ownership** recursively on `app-data` to guarantee UID/GID alignment.

A handler (`Recreate OtterWiki container`) fires `docker compose up -d --force-recreate` whenever the compose file changes, ensuring config updates take effect immediately.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
Browser → Pi-hole DNS (wiki.home) → orin-nano:8080 → container:80 → OtterWiki app
                                                              ↕
                                              /opt/otterwiki/app-data (bind mount)
```

Pi-hole resolves `wiki.home` to the orin-nano IP. Traffic hits host port 8080, which Docker forwards to port 80 inside the container. All persistent state (Git repo, SQLite DB, uploaded files) lives under `/opt/otterwiki/app-data` on the host filesystem—surviving container recreation.

### Migration Path

If orin-nano needs to be replaced, the runbook (`migrate-otterwiki.md`) prescribes:

1. **Stop** the container on the source node (`docker-compose down`).
2. **Rsync** `/opt/otterwiki/app-data/` to the target, preserving UIDs (`rsync -aHAX --numeric-ids`).
3. **Update** `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml` to point at the new node.
4. **Verify** with `ansible-playbook --check --diff`, then apply and confirm `http://wiki.home` loads correctly.

### Key Ports and Services Summary

| Node | Service | Port |
|---|---|---|
| `orin-nano` | OtterWiki (Docker) | 8080 |
| `orin-nano` | Docker daemon | 2376 (socket) |

The playbook uses `become: true` (root) for apt installs and systemd management, then delegates file ownership to `maynard` (UID 1000) to match the container's `PUID`/`PGID` environment variables. This avoids permission mismatches on the bind mount.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:31 AM EST.*
