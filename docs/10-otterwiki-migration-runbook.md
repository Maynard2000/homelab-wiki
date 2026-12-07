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
| **Timezone** | `America/New_York` |

---

## 2. What Each Component Does in Plain English

### OtterWiki Container

OtterWiki is a Markdown-based wiki engine. It stores all pages as files in a Git-backed repository inside the container at `/app-data/repository`. When you write or edit a page through the web UI (or via the `wiki_write` tool), changes are auto-committed to that repository. This gives you version history, easy backups, and human-readable content on disk.

### Docker Compose Stack

The `docker-compose.yml` defines a single service called `otterwiki`. It pulls the `redimp/otterwiki:2` image, maps host port 8080 to the container's internal port 80, and bind-mounts `/opt/otterwiki/app-data` from the host into `/app-data` inside the container. The container is set to `restart: unless-stopped`, so Docker will bring it back automatically after a reboot or crash. Environment variables `PUID=1000` and `PGID=1000` ensure the process inside the container runs as the same user that owns the bind-mounted data on the host, preventing permission mismatches.

### Ansible Playbook (`otterwiki.yml`)

The playbook automates the full lifecycle:

1. **Installs `docker-compose-v2`** via apt if not already present.
2. **Creates the directory structure** (`/opt/otterwiki` and `/opt/otterwiki/app-data`) with the correct ownership (`maynard:maynard`) and setgid permissions (`2775`).
3. **Writes the `docker-compose.yml`** to disk. If the file content changes, a handler fires to force-recreate the container.
4. **Ensures Docker service is enabled and running** via systemd.
5. **Brings the stack up** with `docker compose up -d --remove-orphans`.
6. **Enforces recursive ownership** on the app-data directory to guarantee no permission drift.

### Pi-hole Upstream Dependency

The `pihole.yml` playbook references the orin-nano node's IP as an upstream DNS entry. If OtterWiki is migrated to a new node, the upstream IP in `pihole.yml` must be updated to match, or DNS resolution for `wiki.home` will break.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
homelab-iac/playbooks/otterwiki.yml
        │
        ▼
  orin-nano (orin-nano in inventory.ini)
        │
        ├─ apt: docker-compose-v2
        ├─ mkdir: /opt/otterwiki/{,app-data}  (maynard:maynard, 2775)
        ├─ copy: docker-compose.yml
        ├─ systemd: docker enabled + started
        ├─ command: docker compose up -d --remove-orphans
        └─ file: recursive chown on app-data
```

### Port and Network Wiring

| Layer | Detail |
|---|---|
| **DNS** | Pi-hole resolves `wiki.home` → orin-nano IP |
| **Host port** | `8080` on orin-nano |
| **Container port** | `80` inside the OtterWiki container |
| **Mapping** | `8080:80` in `docker-compose.yml` |

### Data Flow

```
User / wiki_write tool
        │
        ▼
  http://wiki.home:8080
        │
        ▼ (Docker port map)
  Container :80 (OtterWiki web UI)
        │
        ▼ (bind mount)
  /opt/otterwiki/app-data/repository  ← Git-backed Markdown files
```

All persistent state lives on the host at `/opt/otterwiki/app-data`. The container writes to `/app-data`, which is the same directory on the host filesystem. This means you can back up, rsync, or inspect the wiki data without entering the container.

### Migration Procedure

If OtterWiki needs to move to a new node, the documented runbook prescribes four steps:

| Step | Action | Command |
|---|---|---|
| 1 | Stop container on source | `docker-compose -f /opt/otterwiki/docker-compose.yml down` |
| 2 | Sync data to target | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/` |
| 3 | Update Ansible | Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`; verify with `--check --diff` |
| 4 | Verify & clean up | Confirm `http://wiki.home` loads pages and logins correctly, then decommission old host |

The `rsync -aHAX --numeric-ids` flags are critical: they preserve hard links, ACLs, extended attributes, and numeric UID/GID mappings so the container's `PUID=1000`/`PGID=1000` continues to match file ownership on the new host.

### Handler: Container Recreation

The playbook includes a handler named `Recreate OtterWiki container`. It fires only when the `docker-compose.yml` file content changes (detected by the `copy` module's checksum). The handler runs:

```bash
docker compose -f /opt/otterwiki/docker-compose.yml up -d --force-recreate
```

This ensures that any change to image tag, port mapping, environment variables, or volume mounts takes effect immediately without manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:21 AM EST.*
