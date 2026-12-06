# Service Deep-Dive: OtterWiki

## 1. What Is Installed and Configured

OtterWiki is a lightweight, self-hosted Markdown wiki running as a Docker container on the **orin-nano** node. It serves the homelab's internal knowledge base at `http://wiki.home` on port **8080**. The entire stack is managed through Ansible playbooks in the `homelab-iac` repository and uses a bind-mounted directory for persistent data storage.

| Attribute | Value |
|---|---|
| **Service** | OtterWiki (`redimp/otterwiki:2`) |
| **Host node** | `orin-nano` |
| **URL** | `http://wiki.home` |
| **Port** | 8080 (host) → 80 (container) |
| **Data directory** | `/opt/otterwiki/app-data` |
| **Compose file** | `/opt/otterwiki/docker-compose.yml` |
| **Ansible playbook** | `~/homelab-iac/playbooks/otterwiki.yml` |
| **Container user/group** | UID 1000 / GID 1000 (`maynard`) |
| **Directory permissions** | `2775` (setgid, owner+group rwx) |
| **Restart policy** | `unless-stopped` |

---

## 2. What Each Component Does in Plain English

### OtterWiki Container

OtterWiki is a Markdown-based wiki engine. It stores all pages as files in a Git-backed repository inside the container at `/app-data/repository`. When you write or edit a page through the web UI (or via the `wiki_write` tool), changes are auto-committed to that repository. This gives you version history, easy backups, and human-readable content on disk.

### Docker Compose Stack

The `docker-compose.yml` defines a single service called `otterwiki`. It pulls the `redimp/otterwiki:2` image, maps host port 8080 to the container's internal port 80, and bind-mounts `/opt/otterwiki/app-data` from the host into `/app-data` inside the container. The container is set to `restart: unless-stopped`, so Docker will bring it back automatically after a reboot or crash.

### Ansible Playbook (`otterwiki.yml`)

The playbook automates the full lifecycle:

1. **Installs `docker-compose-v2`** via apt if not already present.
2. **Creates the directory structure** (`/opt/otterwiki` and `/opt/otterwiki/app-data`) with the correct ownership (`maynard:maynard`) and setgid permissions (`2775`).
3. **Writes the `docker-compose.yml`** to disk. If the file content changes, a handler fires to force-recreate the container.
4. **Ensures Docker is enabled and running** as a systemd service.
5. **Brings the stack up** with `docker compose up -d --remove-orphans`.
6. **Enforces ownership recursively** on `app-data` to prevent permission drift.

### Pi-hole Integration

Pi-hole handles DNS resolution for `wiki.home`, pointing it at the orin-nano node's IP address. The upstream IP in `~/homelab-iac/playbooks/pihole.yml` must be updated whenever OtterWiki migrates to a new node.

---

## 3. How It Is Deployed and Wired Together

### Port and Network Flow

```
Browser → Pi-hole DNS (wiki.home → orin-nano IP)
        → orin-nano:8080
        → Docker port mapping → container:80
        → OtterWiki web UI
```

Pi-hole resolves `wiki.home` to the orin-nano's IP. Traffic hits host port 8080, which Docker forwards to port 80 inside the container. No reverse proxy or TLS termination is configured—this is a plain HTTP service on the local network.

### Data Flow and Persistence

All persistent state lives in `/opt/otterwiki/app-data` on the host, bind-mounted to `/app-data` inside the container. This directory contains:

- **`/app-data/repository`** — the Git-backed Markdown page store. Every edit via the web UI or `wiki_write` tool auto-commits here.
- **SQLite database** — OtterWiki's internal state (user accounts, page metadata, settings).

The setgid bit (`2775`) on the directory ensures new files inherit the `maynard` group, preventing permission mismatches between the container process (UID 1000) and the host user.

### Migration Procedure

A documented runbook exists at `homelab-iac/docs/runbooks/migrate-otterwiki.md` for moving OtterWiki between nodes. The four-step process:

| Step | Action | Command |
|---|---|---|
| 1 | Stop container on source | `docker-compose -f /opt/otterwiki/docker-compose.yml down` |
| 2 | Sync data to target | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/` |
| 3 | Update Ansible inventory | Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`, then verify with `ansible-playbook --check --diff` |
| 4 | Verify and clean up | Confirm `http://wiki.home` loads pages and logins correctly, then decommission old host |

The `rsync -aHAX --numeric-ids` flags are critical: they preserve hard links, ACLs, extended attributes, and numeric UID/GID mappings so the container's SQLite database and Git repository remain consistent on the new node. Stopping the container first prevents SQLite corruption from a mid-write sync.

### Systemd and Docker Integration

Docker itself runs as a systemd service (`docker.service`), enabled and started by the playbook. The OtterWiki container does not have its own systemd unit—it relies on Docker's `restart: unless-stopped` policy. When the host reboots, systemd starts Docker, and Docker in turn restarts the OtterWiki container automatically.

### Handler-Driven Recreation

The Ansible playbook uses a handler pattern: if the `docker-compose.yml` content changes during a playbook run, the `Recreate OtterWiki container` handler fires `docker compose up -d --force-recreate`. This ensures configuration changes (port mappings, environment variables, volume mounts) take effect immediately without manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:48 UTC.*
