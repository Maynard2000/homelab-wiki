# Service Deep-Dive: OtterWiki

## 1. What Is Installed and Configured

OtterWiki is a lightweight, self-hosted wiki service running as a Docker container on the **orin-nano** node. It serves the homelab's internal knowledge base at `http://wiki.home` on port **8080**. The entire stack is managed through Ansible playbooks in the `homelab-iac` repository and uses a bind-mounted directory for persistent data storage.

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

The `pihole.yml` playbook contains an upstream DNS record that resolves `wiki.home` to the orin-nano node's IP address. This is how the friendly URL reaches the container — Pi-hole acts as the homelab's DNS resolver, and the A record points `wiki.home` at port 8080 on orin-nano.

---

## 3. How It Is Deployed and Wired Together

### Port and Network Flow

```
Browser / wiki_write tool
        │
        ▼
  Pi-hole DNS  ──resolves──▶  wiki.home → orin-nano IP
        │
        ▼
  orin-nano:8080  ──Docker port map──▶  container:80
        │
        ▼
  OtterWiki (redimp/otterwiki:2)
        │
        ▼
  /app-data/repository  (bind-mounted from /opt/otterwiki/app-data)
```

The container listens on port 80 internally. Docker's port mapping exposes it on host port 8080. Pi-hole resolves `wiki.home` to the orin-nano IP, so any device on the network can reach the wiki at `http://wiki.home` (port 8080 is the default for HTTP on this host).

### Data Persistence

All wiki content lives under `/opt/otterwiki/app-data` on the host filesystem. This directory is bind-mounted into the container at `/app-data`. Inside the container, OtterWiki maintains a Git repository at `/app-data/repository` — every page edit is auto-committed, giving full version history. Because the data lives on the host, you can back it up, rsync it, or inspect it without entering the container.

### Systemd and Restart Policy

Docker itself runs as a systemd service (`docker.service`). The playbook ensures it is `enabled: true` and `state: started`. The OtterWiki container uses Docker's own restart policy (`restart: unless-stopped`), so Docker will automatically restart the container after a host reboot or container crash. There is no separate systemd unit for OtterWiki itself — Docker manages the container lifecycle.

### Migration Procedure

If orin-nano needs to be replaced or the wiki moved to another node, a four-step runbook exists in `homelab-iac/docs/runbooks/migrate-otterwiki.md`:

| Step | Action | Command |
|---|---|---|
| 1 | Stop container on source | `docker-compose -f /opt/otterwiki/docker-compose.yml down` |
| 2 | Sync data to target | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/` |
| 3 | Update Ansible | Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`, then verify with `ansible-playbook --check --diff` |
| 4 | Verify and clean up | Confirm `http://wiki.home` loads pages and logins, then decommission old host |

The `rsync` flags are critical: `-aHAX` preserves ACLs, hard links, and extended attributes, while `--numeric-ids` ensures the container's UID 1000 / GID 1000 mapping survives the transfer. Stopping the container first prevents SQLite or Git corruption during the copy.

### Handler Logic

The Ansible playbook includes a handler called **Recreate OtterWiki container**. It fires only when the `docker-compose.yml` file content changes (detected by the `copy` module's checksum comparison). The handler runs `docker compose up -d --force-recreate`, which tears down the old container and starts a fresh one with the updated configuration. This ensures config changes take effect immediately without manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:01 UTC.*
