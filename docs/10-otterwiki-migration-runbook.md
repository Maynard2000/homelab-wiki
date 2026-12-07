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
4. **Ensures Docker is enabled and running** via systemd.
5. **Brings the stack up** with `docker compose up -d --remove-orphans`, skipping execution in check mode.
6. **Enforces recursive ownership** on `app-data` to guarantee no permission drift.

### Pi-hole Dependency

The `pihole.yml` playbook contains an upstream IP reference pointing to the node running OtterWiki. If OtterWiki migrates to a new host, the upstream IP in `pihole.yml` must be updated to match, or DNS resolution for `wiki.home` will break.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
Browser / wiki_write tool
        │
        ▼
  Pi-hole DNS  ──►  wiki.home resolves to orin-nano IP
        │
        ▼
  orin-nano:8080  ──►  Docker port map  ──►  container:80
        │
        ▼
  /app-data/repository  (bind-mounted from /opt/otterwiki/app-data)
        │
        ▼
  Git-backed Markdown files on host disk
```

### Port and Network Wiring

| Layer | Detail |
|---|---|
| **DNS** | Pi-hole resolves `wiki.home` → orin-nano's IP |
| **Host port** | `8080` exposed on orin-nano |
| **Container port** | `80` (OtterWiki's internal HTTP server) |
| **Mapping** | `8080:80` in `docker-compose.yml` |

### Systemd and Process Management

Docker itself runs as a systemd service (`docker.service`), which the playbook enables and starts. The OtterWiki container is not a systemd unit directly; instead, Docker's `restart: unless-stopped` policy handles automatic recovery. The Ansible playbook ensures the stack is up on every run via `docker compose up -d`.

### Migration Procedure

The runbook at `homelab-iac/docs/runbooks/migrate-otterwiki.md` documents a four-step migration:

| Step | Action | Command |
|---|---|---|
| **1** | Stop container on source | `docker-compose -f /opt/otterwiki/docker-compose.yml down` |
| **2** | Sync data to target | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/` |
| **3** | Update Ansible inventory & Pi-hole upstream | Edit `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`, then verify with `ansible-playbook --check --diff` |
| **4** | Verify and clean up | Confirm `http://wiki.home` loads pages and logins correctly |

Stopping the container before rsync is critical to prevent SQLite or Git corruption from writing during the copy. The `--numeric-ids` flag preserves the UID/GID mapping so the container's `PUID`/`PGID` environment variables continue to match file ownership on the new host.

### Handler Logic

The playbook uses a single handler — **Recreate OtterWiki container** — which runs `docker compose up -d --force-recreate`. This fires only when the `docker-compose.yml` file content actually changes (detected by the `copy` module's checksum comparison), ensuring zero-downtime on idempotent re-runs while guaranteeing a clean restart when configuration changes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 06:55 AM EST.*
