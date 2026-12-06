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

Pi-hole handles DNS resolution for `wiki.home`, pointing it to the `orin-nano` node's IP address. The upstream IP in `~/homelab-iac/playbooks/pihole.yml` must be updated whenever OtterWiki is migrated to a new node.

---

## 3. How It Is Deployed and Wired Together

### Port and Network Flow

```
Browser → wiki.home:8080 → orin-nano host → container :80 → OtterWiki app
```

Pi-hole resolves `wiki.home` to the orin-nano IP. No reverse proxy or TLS termination is configured—traffic is plain HTTP on port 8080.

### Data Flow

All persistent state lives in `/opt/otterwiki/app-data` on the host, bind-mounted to `/app-data` inside the container. The Git-backed repository at `/app-data/repository` stores every wiki page as a Markdown file. The container runs as UID 1000 / GID 1000 (matching the `maynard` user), and the setgid bit (`2775`) on the directory ensures new files inherit the correct group ownership.

### Migration Procedure

If OtterWiki needs to move to a different node, the runbook at `homelab-iac/docs/runbooks/migrate-otterwiki.md` defines a four-step process:

| Step | Action | Command |
|---|---|---|
| 1 | Stop container on source | `docker-compose -f /opt/otterwiki/docker-compose.yml down` |
| 2 | Sync data to target | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/` |
| 3 | Update Ansible inventory | Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`, then verify with `ansible-playbook --check --diff` |
| 4 | Verify and clean up | Confirm `http://wiki.home` loads pages and logins correctly, then decommission old host |

The `rsync -aHAX --numeric-ids` flags are critical: they preserve hard links, ACLs, extended attributes, and numeric UID/GID mappings so the container's SQLite database and Git repository remain consistent on the new host.

### Integration with Raphael Tooling

Raphael's `wiki_write` tool writes directly into the OtterWiki Git repository at `/opt/otterwiki/app-data/repository`, auto-committing changes. The `wiki_search` and `wiki_read` tools query the same repository. The `_wiki_planner.py` module tracks OtterWiki alongside the AST Repo Mapper as a watched service, ensuring documentation stays in sync with infrastructure changes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:48 UTC.*
