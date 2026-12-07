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
5. **Brings the stack up** with `docker compose up -d --remove-orphans`.
6. **Enforces ownership** recursively on the app-data directory to guarantee no permission drift.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
Browser → http://wiki.home:8080 → Docker port mapping → Container :80
                                        ↓
                              /app-data (bind mount)
                                        ↓
                    Host: /opt/otterwiki/app-data/
                              ├── repository/   (Git-backed Markdown pages)
                              └── (SQLite DB, config)
```

All persistent state lives on the host filesystem. The container is stateless—delete and recreate it at any time without data loss.

### Port and Network Wiring

Pi-hole (running on the same or adjacent infrastructure) forwards `wiki.home` to the orin-nano's IP on port 8080. The Ansible playbook for Pi-hole (`pihole.yml`) holds the upstream IP that must be updated if the wiki migrates to a different node.

### Migration Procedure

The runbook at `homelab-iac/docs/runbooks/migrate-otterwiki.md` documents a four-step migration:

| Step | Action | Command |
|---|---|---|
| 1 | Stop container on source | `docker-compose -f /opt/otterwiki/docker-compose.yml down` |
| 2 | Sync data to target | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/` |
| 3 | Update Ansible inventory | Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`, then verify with `ansible-playbook --check --diff` |
| 4 | Verify and clean up | Confirm `http://wiki.home` loads pages and logins correctly |

Stopping the container before rsync is critical to prevent SQLite or Git corruption from mid-write state.

### Integration with Raphael Tooling

Raphael's `wiki_write` tool commits new or updated pages directly into `/opt/otterwiki/app-data/repository` on the host. The `wiki_search` and `wiki_read` tools query the same repository. The `_wiki_planner.py` module tracks OtterWiki alongside the AST Repo Mapper (port 8003) as a paired service for documentation generation workflows.

### Systemd and Restart Resilience

There is no dedicated systemd unit for OtterWiki itself—Docker's `restart: unless-stopped` policy handles recovery. However, the playbook ensures the Docker daemon is enabled at boot (`systemd: name=docker, enabled=true, state=started`), which in turn brings the container back up automatically after any host reboot.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:00 PM EST.*
