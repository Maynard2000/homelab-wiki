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

The `docker-compose.yml` defines a single service called `otterwiki`. It pulls the `redimp/otterwiki:2` image, maps host port 8080 to the container's internal port 80, and bind-mounts `/opt/otterwiki/app-data` from the host into `/app-data` inside the container. The container is set to `restart: unless-stopped`, so Docker will bring it back automatically after a reboot or crash.

### Ansible Playbook (`otterwiki.yml`)

The playbook targets `hosts: orin-nano` with `become: true` and performs these tasks in order:

- **Install `docker-compose-v2`** via `apt` (cached for 3600 s).
- **Create directories** `/opt/otterwiki` and `/opt/otterwiki/app-data`, owned by `maynard:maynard` with mode `2775`.
- **Deploy the compose file** to `/opt/otterwiki/docker-compose.yml` (mode `0664`).
- **Ensure Docker is enabled and running** via systemd.
- **Bring the stack up** with `docker compose up -d --remove-orphans`.
- **Enforce recursive ownership** on `app-data` to guarantee UID/GID consistency.

A handler named **Recreate OtterWiki container** fires whenever the compose file changes, running `docker compose up -d --force-recreate` to apply the new config without manual intervention.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
Browser → http://wiki.home:8080
        → Pi-hole DNS resolves wiki.home → orin-nano IP
        → Docker maps host :8080 → container :80
        → OtterWiki reads/writes /app-data (bind mount)
        → Git repo at /app-data/repository stores page history
```

All persistent state lives under `/opt/otterwiki/app-data` on the host. The bind mount means you can back up, rsync, or inspect the wiki's Git history directly on the host filesystem without entering the container.

### Migration Procedure

If the wiki needs to move to a new node, the runbook prescribes four steps:

1. **Stop** the container on the source node:
   ```bash
   docker-compose -f /opt/otterwiki/docker-compose.yml down
   ```

2. **Sync data** with `rsync`, preserving UIDs and permissions:
   ```bash
   rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ \
     user@target-node:/opt/otterwiki/app-data/
   ```

3. **Update Ansible playbooks** — change `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml` to point at the new node. Validate with:
   ```bash
   ansible-playbook -i ~/homelab-iac/inventory.ini \
     ~/homelab-iac/playbooks/otterwiki.yml --check --diff
   ```

4. **Verify** that `http://wiki.home` loads pages and logins correctly, then clean up the old host.

### Key Ports and Services on `orin-nano`

OtterWiki coexists with other Tier-0 sidecars on the same node. The relevant port map:

| Service | Port |
|---|---|
| OtterWiki | 8080 |
| STT (faster-whisper) | 8001 |
| Raphael TTS | 8880 |
| RAG API | 8002 |
| Qdrant | 6333 |

Each service runs independently; OtterWiki has no direct dependency on the others. Pi-hole handles DNS resolution for `wiki.home`, forwarding to the correct node IP. If the node changes, updating `pihole.yml` ensures DNS stays in sync with the new deployment target.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:55 AM EST.*
