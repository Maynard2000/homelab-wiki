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

Pi-hole handles DNS resolution for `wiki.home`, pointing it to the orin-nano node's IP address. The upstream IP in `~/homelab-iac/playbooks/pihole.yml` must be updated whenever OtterWiki migrates to a new node.

---

## 3. How It Is Deployed and Wired Together

### Port and Network Flow

```
Browser / wiki_write tool
        │
        ▼
  Pi-hole DNS ──► wiki.home resolves to orin-nano IP
        │
        ▼
  orin-nano:8080 (host)
        │
        ▼
  Docker port mapping ──► container:80
        │
        ▼
  OtterWiki (Flask/gunicorn)
        │
        ▼
  /app-data/repository (bind-mounted from /opt/otterwiki/app-data)
```

Pi-hole resolves `wiki.home` to the orin-nano's IP. Traffic hits host port 8080, which Docker forwards to port 80 inside the container. The container's internal web server serves the wiki from the Git-backed repository stored on the bind mount.

### Data Flow and Persistence

All persistent state lives under `/opt/otterwiki/app-data` on the host. Inside the container, this is mounted at `/app-data`. The critical subdirectory is `/app-data/repository`, which is a Git repository containing every wiki page as a Markdown file. Writes via the web UI or the `wiki_write` tool are auto-committed to this repository, giving full version history. The bind mount means data survives container recreation, image upgrades, and host reboots.

### Systemd and Docker Integration

Docker itself runs as a systemd service (`docker.service`). The Ansible playbook ensures it is `enabled: true` and `state: started`. The OtterWiki container does not have its own systemd unit; instead, Docker's `restart: unless-stopped` policy handles automatic recovery. When the Docker daemon starts on boot, it brings the container back up.

### Migration Procedure

The runbook at `homelab-iac/docs/runbooks/migrate-otterwiki.md` documents a four-step migration process:

| Step | Action | Command |
|---|---|---|
| **1. Stop source** | Tear down the container to prevent SQLite/Git corruption | `docker-compose -f /opt/otterwiki/docker-compose.yml down` |
| **2. Sync data** | Copy app-data preserving UIDs and permissions | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/` |
| **3. Update IaC** | Point playbooks at the new node | Update `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`, then verify with `ansible-playbook --check --diff` |
| **4. Verify** | Confirm wiki loads and logins work | Browse to `http://wiki.home`, then clean up old host |

The `rsync -aHAX --numeric-ids` flags are critical: `-a` preserves permissions and timestamps, `-H` keeps hard links, `-A` preserves ACLs, `-X` preserves extended attributes, and `--numeric-ids` ensures the container's UID 1000 / GID 1000 mapping stays intact on the target node.

### Playbook Task Details

The `otterwiki.yml` playbook uses these key variables:

| Variable | Value | Purpose |
|---|---|---|
| `wiki_user` | `maynard` | Owner of all wiki files and directories |
| `wiki_dir` | `/opt/otterwiki` | Root installation directory |
| `wiki_port` | `8080` | Host port mapped to container port 80 |

The compose file is written inline via `ansible.builtin.copy` with `content:` rather than templated from a separate file, keeping the entire service definition in one place. The handler `Recreate OtterWiki container` fires only when the compose file content actually changes, using `docker compose up -d --force-recreate` to ensure a clean restart with the new configuration. The final task enforces recursive ownership on `app-data` to catch any permission drift that may have occurred during manual edits or container operations.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:54 UTC.*
