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
4. **Ensures Docker is enabled and running** as a systemd service.
5. **Brings the stack up** with `docker compose up -d --remove-orphans`.
6. **Enforces ownership recursively** on `app-data` to prevent permission drift.

### Pi-hole Integration

Pi-hole handles DNS resolution for `wiki.home`, pointing it at the orin-nano node's IP address. The upstream IP is configured in `~/homelab-iac/playbooks/pihole.yml`. If the wiki ever migrates to a different node, that playbook must be updated with the new target IP to keep DNS resolution intact.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

The full deployment is driven by a single Ansible command:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml
```

The playbook targets `hosts: orin-nano` with `become: true` (root privileges). It runs tasks sequentially:

| Step | Task | Mechanism |
|---|---|---|
| 1 | Install `docker-compose-v2` | `ansible.builtin.apt` with `cache_valid_time: 3600` |
| 2 | Create `/opt/otterwiki` and `app-data` | `ansible.builtin.file` loop, mode `2775` |
| 3 | Write `docker-compose.yml` | `ansible.builtin.copy` with inline content |
| 4 | Enable and start Docker | `ansible.builtin.systemd` |
| 5 | Bring stack up | `ansible.builtin.command` (`docker compose up -d --remove-orphans`) |
| 6 | Enforce ownership | `ansible.builtin.file` with `recurse: true` |

A **handler** named `Recreate OtterWiki container` fires only when the compose file content changes (step 3). It runs `docker compose up -d --force-recreate`, ensuring the container picks up any configuration changes without manual intervention.

### Data Flow

```
User/Tool → http://wiki.home:8080 → Docker port map → container:80
                                                        ↓
                                              /app-data/repository (Git-backed)
                                                        ↑
                                              bind mount from /opt/otterwiki/app-data
```

All wiki content lives on the host filesystem at `/opt/otterwiki/app-data`. The container writes to this path via the bind mount, and the data survives container recreation, image updates, and host reboots. The `wiki_write` tool (used by Raphael) commits directly into this repository, making every knowledge-base edit traceable through Git history.

### Migration Procedure

The runbook at `homelab-iac/docs/runbooks/migrate-otterwiki.md` documents a four-step migration if the wiki needs to move to a different node:

1. **Stop the container** on the source node with `docker-compose -f /opt/otterwiki/docker-compose.yml down` to prevent SQLite or Git corruption from a live copy.
2. **Sync data** with `rsync -aHAX --numeric-ids` to preserve UIDs, ACLs, and the setgid permissions on the target.
3. **Update Ansible** — change `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `--check --diff`.
4. **Verify and clean up** — confirm `http://wiki.home` loads pages and logins correctly before decommissioning the old host.

### Port and Network Summary

| Component | Listens On | Purpose |
|---|---|---|
| OtterWiki container | `80` (internal) | Web UI and API |
| Host port mapping | `8080` | Exposed to LAN via Pi-hole DNS |
| Pi-hole | DNS (53) | Resolves `wiki.home` → orin-nano IP |

No reverse proxy or TLS termination is configured — the wiki is served over plain HTTP on the local network, which is appropriate for a trusted homelab environment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 07:47 PM EST.*
