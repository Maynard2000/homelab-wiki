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
5. **Brings the stack up** with `docker compose up -d --remove-orphans`, skipping execution in check mode.
6. **Enforces recursive ownership** on the app-data directory to guarantee no permission drift.

### Pi-hole Dependency

The `pihole.yml` playbook contains an upstream IP reference pointing to the node running OtterWiki. If OtterWiki migrates to a new node, the upstream IP in `pihole.yml` must be updated to match, or DNS resolution for `wiki.home` will break.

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
  orin-nano:8080  ──►  Docker port mapping  ──►  container:80
        │
        ▼
  OtterWiki reads/writes /app-data/repository
        │
        ▼
  Bind mount: /opt/otterwiki/app-data (host) ↔ /app-data (container)
```

All page content lives on the host filesystem at `/opt/otterwiki/app-data`. The container never stores data in its own writable layer—everything persists through the bind mount. This means backing up or migrating the wiki is simply a matter of syncing that one directory.

### Port and Network Wiring

| Layer | Detail |
|---|---|
| **DNS** | Pi-hole resolves `wiki.home` to the orin-nano node IP |
| **Host port** | `8080` (configurable via `wiki_port` var in the playbook) |
| **Container port** | `80` (OtterWiki's internal HTTP server) |
| **Mapping** | Docker `-p 8080:80` via compose `ports:` directive |

No reverse proxy or TLS termination is configured at this layer—traffic hits the container directly on port 8080.

### Migration Procedure

The runbook at `homelab-iac/docs/runbooks/migrate-otterwiki.md` documents a four-step migration if OtterWiki needs to move to a different node:

| Step | Action | Command |
|---|---|---|
| **1** | Stop container on source node | `docker-compose -f /opt/otterwiki/docker-compose.yml down` |
| **2** | Sync data to target node | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/` |
| **3** | Update Ansible inventory | Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`; verify with `ansible-playbook --check --diff` |
| **4** | Verify and clean up | Confirm `http://wiki.home` loads pages and logins correctly, then decommission old host |

The `rsync` flags are critical: `-a` preserves permissions and timestamps, `-H` keeps hard links, `-A` preserves ACLs, `-X` preserves extended attributes, and `--numeric-ids` ensures the container's UID/GID mapping (1000:1000) stays intact on the new host. Stopping the container first prevents SQLite or Git repository corruption during the sync.

### Handler Logic

The playbook uses a single Ansible handler—**Recreate OtterWiki container**—that fires only when the `docker-compose.yml` file content actually changes. It runs `docker compose up -d --force-recreate`, which tears down the old container and spins up a fresh one with the new configuration. This avoids unnecessary restarts on every playbook run while guaranteeing config changes take effect immediately.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:41 AM EST.*
