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

The `pihole.yml` playbook contains an upstream DNS record that resolves `wiki.home` to the orin-nano's IP address. When migrating OtterWiki to a new node, this upstream IP must be updated to point to the new host.

---

## 3. How It Is Deployed and Wired Together

### Port and Network Flow

```
Client → wiki.home:8080 → Docker port mapping → Container :80 → OtterWiki app
```

Pi-hole resolves `wiki.home` to the orin-nano's IP. No reverse proxy or TLS termination is configured—traffic is plain HTTP on port 8080.

### Data Flow and Persistence

All persistent state lives in `/opt/otterwiki/app-data` on the host, bind-mounted to `/app-data` inside the container. This directory contains:

- The Git-backed page repository (`/app-data/repository`)
- SQLite database and configuration files used by OtterWiki

Because the data is bind-mounted, the container is stateless and can be recreated or migrated without data loss—provided the `app-data` directory travels with it.

### Migration Procedure

The runbook (`migrate-otterwiki.md`) documents a four-step process for moving OtterWiki between nodes:

| Step | Action | Command |
|---|---|---|
| 1 | Stop container on source | `docker-compose -f /opt/otterwiki/docker-compose.yml down` |
| 2 | Sync data to target | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/` |
| 3 | Update Ansible inventory | Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`; verify with `--check --diff` |
| 4 | Apply and verify | Run playbooks, confirm `http://wiki.home` loads, then clean up old host |

The `rsync` flags are critical: `-a` preserves permissions and timestamps, `-H` keeps hard links, `-A` preserves ACLs, `-X` preserves extended attributes, and `--numeric-ids` ensures the container's UID 1000 / GID 1000 mapping survives the transfer intact.

### Handler Logic

The `otterwiki.yml` playbook uses an Ansible handler called **Recreate OtterWiki container**. This handler only fires when the `docker-compose.yml` file content actually changes on disk. When triggered, it runs:

```bash
docker compose -f /opt/otterwiki/docker-compose.yml up -d --force-recreate
```

This ensures configuration changes (port mappings, volume mounts, environment variables) take effect immediately without manual intervention.

### Systemd and Docker Integration

The playbook ensures the `docker` systemd unit is `enabled: true` and `state: started` before attempting to bring up the OtterWiki stack. This guarantees Docker is available at boot time and that the container's `restart: unless-stopped` policy will function correctly after a node reboot.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:50 UTC.*
