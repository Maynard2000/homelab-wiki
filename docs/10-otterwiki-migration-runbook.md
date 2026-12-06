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
Browser → wiki.home:80 (via Pi-hole DNS → orin-nano IP)
        → orin-nano:8080 (host port)
        → container:80 (OtterWiki internal)
```

Pi-hole resolves `wiki.home` to the orin-nano's IP. The host exposes port 8080, which Docker maps to port 80 inside the container. No reverse proxy is needed for basic access.

### Data Flow and Persistence

All persistent state lives under `/opt/otterwiki/app-data` on the host. This directory is bind-mounted into the container at `/app-data`. Inside that path, OtterWiki maintains a Git-backed repository at `/app-data/repository` where every page edit is auto-committed. The directory is owned by `maynard:maynard` with mode `2775` (setgid), ensuring new files inherit the group and the container's UID 1000 / GID 1000 can read and write without permission errors.

### Systemd and Container Lifecycle

Docker itself runs as a systemd unit (`docker.service`). The playbook ensures it is `enabled: true` and `state: started`. OtterWiki does not have its own systemd unit — instead, Docker Compose manages the container lifecycle with `restart: unless-stopped`, meaning Docker will restart the container on boot or crash automatically.

### Migration Procedure

The runbook at `homelab-iac/docs/runbooks/migrate-otterwiki.md` documents a four-step migration:

| Step | Action | Command |
|---|---|---|
| 1 | Stop container on source | `docker-compose -f /opt/otterwiki/docker-compose.yml down` |
| 2 | Sync data to target | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/` |
| 3 | Update Ansible | Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`, then verify with `ansible-playbook --check --diff` |
| 4 | Verify and clean up | Confirm `http://wiki.home` loads pages and logins correctly, then decommission old host |

The `rsync` flags are critical: `-a` preserves permissions and timestamps, `-H` keeps hard links, `-A` and `-X` preserve ACLs and extended attributes, and `--numeric-ids` ensures UID/GID 1000 maps correctly on the target node. Stopping the container first prevents SQLite or Git corruption during the sync.

### Handler Logic

The playbook uses an Ansible handler called `Recreate OtterWiki container`. If the `docker-compose.yml` file content changes during a playbook run, the handler fires `docker compose up -d --force-recreate`, which tears down the old container and starts a fresh one with the updated configuration. This ensures configuration drift is always corrected automatically.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:51 UTC.*
