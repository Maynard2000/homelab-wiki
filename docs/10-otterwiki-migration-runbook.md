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

The `pihole.yml` playbook contains an upstream DNS record that resolves `wiki.home` to the orin-nano's IP address. This is how the friendly URL reaches the container. If the wiki ever migrates to a new node, the upstream IP in `pihole.yml` must be updated to point to the new host.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
Browser → wiki.home:8080 → Pi-hole DNS → orin-nano:8080 → Docker → container:80 → OtterWiki
```

All persistent state lives under `/opt/otterwiki/app-data` on the host. Inside the container, this is mounted at `/app-data`. The Git-backed wiki repository sits at `/app-data/repository`, meaning every page edit is a Git commit on disk.

### Port and Network Mapping

| Layer | Address |
|---|---|
| DNS name | `wiki.home` (resolved by Pi-hole) |
| Host port | `8080` on `orin-nano` |
| Container port | `80` (OtterWiki's internal HTTP server) |
| Bind mount | `/opt/otterwiki/app-data` → `/app-data` |

### Systemd and Process Management

Docker itself runs as a systemd unit (`docker.service`). The playbook ensures it is `enabled: true` and `state: started`. The OtterWiki container is not a systemd unit directly — it is managed by Docker's restart policy (`unless-stopped`). When the host reboots, systemd starts Docker, and Docker in turn starts the OtterWiki container automatically.

### Migration Path

A documented runbook exists at `homelab-iac/docs/runbooks/migrate-otterwiki.md` for moving the wiki between nodes. The procedure is:

1. **Stop the container** on the source node with `docker-compose -f /opt/otterwiki/docker-compose.yml down` to prevent SQLite/Git corruption.
2. **Sync data** with `rsync -aHAX --numeric-ids` to preserve container UIDs and setgid permissions.
3. **Update Ansible** — change `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `ansible-playbook --check --diff`.
4. **Verify** that `http://wiki.home` loads pages and logins correctly before cleaning up the old host.

### Handler Logic

The playbook uses a single handler — **Recreate OtterWiki container** — which runs `docker compose up -d --force-recreate`. This fires only when the `docker-compose.yml` file content changes, ensuring the container picks up configuration updates without unnecessary restarts on every playbook run.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:45 UTC.*
