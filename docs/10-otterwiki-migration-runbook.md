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
6. **Enforces recursive ownership** on `app-data` to guarantee no stray permission drift.

### Pi-hole Dependency

The `pihole.yml` playbook contains an upstream IP reference pointing at orin-nano. If OtterWiki migrates to a new node, that upstream IP must be updated in lockstep to keep DNS resolution for `wiki.home` intact.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
homelab-iac/playbooks/otterwiki.yml
        │
        ▼
  orin-nano (become: true)
        │
        ├─ apt install docker-compose-v2
        ├─ mkdir /opt/otterwiki/{,app-data}  (owner: maynard, mode: 2775)
        ├─ write docker-compose.yml          (mode: 0664)
        │       └─ handler: force-recreate container
        ├─ systemctl enable+start docker
        ├─ docker compose up -d --remove-orphans
        └─ chown -R maynard:maynard app-data
```

### Port and Data Flow

| Layer | Detail |
|---|---|
| **Network** | Pi-hole resolves `wiki.home` → orin-nano IP. Client hits port **8080** on the host. Docker forwards to container port **80**. |
| **Bind mount** | Host `/opt/otterwiki/app-data` ↔ Container `/app-data`. All wiki pages, the Git repository, and SQLite state live here. |
| **Permissions** | Host directory is `2775` owned by `maynard:maynard` (UID/GID 1000). Container runs as `PUID=1000`/`PGID=1000`, matching the host owner exactly. |
| **Restart** | `unless-stopped` policy means Docker restarts the container on daemon boot or unexpected exit. |

### Migration Procedure

A documented runbook (`migrate-otterwiki.md`) covers moving OtterWiki between nodes in four steps:

| Step | Action | Key Detail |
|---|---|---|
| **1 — Stop** | `docker-compose -f /opt/otterwiki/docker-compose.yml down` on source | Prevents SQLite/Git corruption from a live write during sync. |
| **2 — Sync** | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/` | Preserves UIDs, ACLs, and hard links exactly. |
| **3 — Update IaC** | Edit `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`; verify with `ansible-playbook --check --diff` | Dry-run confirms no unintended changes before live apply. |
| **4 — Verify** | Confirm `http://wiki.home` loads pages and logins correctly | Only clean up the old host after verification. |

### Integration with Raphael Tooling

Raphael's `wiki_write` tool commits Markdown pages directly into the OtterWiki Git repository at `/opt/otterwiki/app-data/repository`. The `_wiki_planner.py` module tracks OtterWiki as a watched service and can trigger deep-dive page generation. The `wiki_search` and `wiki_read` tools query the same repository, making OtterWiki the single source of truth for homelab documentation that both humans and Raphael share.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:48 AM EST.*
