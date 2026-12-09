# Service Deep-Dive: OtterWiki

## 1. What Is Installed and Configured

OtterWiki is a lightweight, self-hosted Markdown wiki running as a Docker container on the **orin-nano** node. It serves the homelab's internal knowledge base at `http://wiki.home` on port **8080**. The entire stack is managed through the Ansible playbook `otterwiki.yml` in the `homelab-iac` repository and uses a bind-mounted directory for persistent data storage.

| Attribute | Value |
|---|---|
| **Service** | OtterWiki (`redimp/otterwiki:2`) |
| **Host node** | `orin-nano` |
| **URL** | `http://wiki.home` |
| **Port** | 8080 (host) → 80 (container) |
| **Data directory** | `/opt/otterwiki/app-data` |
| **Compose file** | `/opt/otterwiki/docker-compose.yml` |
| **Ansible playbook** | `homelab-iac/playbooks/otterwiki.yml` |
| **Container user/group** | UID 1000 / GID 1000 (`maynard`) |
| **Directory permissions** | `2775` (setgid, owner+group rwx) |
| **Restart policy** | `unless-stopped` |
| **Timezone** | `America/New_York` |

---

## 2. What Each Component Does in Plain English

### OtterWiki Container

OtterWiki is a Markdown-based wiki engine. It stores all pages as files in a Git-backed repository inside the container at `/app-data/repository`. When you write or edit a page through the web UI (or via the `wiki_write` tool), changes are auto-committed to that repository. This gives you version history, easy backups, and human-readable content on disk.

### Docker Compose Stack

The `docker-compose.yml` defines a single service called `otterwiki`. It pulls the `redimp/otterwiki:2` image, maps host port 8080 to the container's internal port 80, and bind-mounts `/opt/otterwiki/app-data` from the host into `/app-data` inside the container. The container is set to `restart: unless-stopped`, so Docker will bring it back after a reboot or crash. Environment variables `PUID=1000` and `PGID=1000` ensure the container process runs as the `maynard` user, matching the host directory ownership.

### Ansible Playbook (`otterwiki.yml`)

The playbook targets `hosts: orin-nano` and runs with `become: true` (root). It performs these tasks in order:

1. **Install `docker-compose-v2`** via apt.
2. **Create directories** `/opt/otterwiki` and `/opt/otterwiki/app-data` owned by `maynard` with mode `2775`.
3. **Deploy `docker-compose.yml`** with the full service definition (image, ports, volumes, env vars).
4. **Ensure Docker is enabled and running** via systemd.
5. **Bring the stack up** with `docker compose up -d --remove-orphans`.
6. **Enforce recursive ownership** on `app-data` to `maynard:maynard`.

A handler named `Recreate OtterWiki container` fires when the compose file changes, running `docker compose up -d --force-recreate` to apply config updates without manual intervention.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
Browser → wiki.home:8080 → Docker port mapping → container:80 (OtterWiki)
                                                      ↓
                                          /app-data (bind mount)
                                                      ↓
                                    /opt/otterwiki/app-data (host disk)
```

All wiki pages, Git history, and user data live on the host filesystem under `/opt/otterwiki/app-data`. The container reads and writes through the bind mount, so data survives container recreation.

### Migration Procedure

If OtterWiki needs to move to a new node, the runbook prescribes four steps:

1. **Stop** the container on the source node (`docker-compose down`).
2. **Sync** data with `rsync -aHAX --numeric-ids` to preserve UIDs/GIDs.
3. **Update** the `hosts:` target in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `--check --diff`.
4. **Verify** that `http://wiki.home` loads correctly, then clean up the old host.

### Key Ports and Services on `orin-nano`

OtterWiki coexists with other Tier-0 sidecars on the same node:

| Service | Port |
|---|---|
| OtterWiki | 8080 |
| STT (faster-whisper) | 8001 |
| Raphael TTS | 8880 |
| RAG API | 8002 |
| Qdrant | 6333 |

All services run under the `maynard` user and are deployed via separate Ansible playbooks targeting `orin-nano`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:20 PM EST.*
