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

The `docker-compose.yml` defines a single service called `otterwiki`. It pulls the `redimp/otterwiki:2` image, maps host port 8080 to the container's internal port 80, and bind-mounts `/opt/otterwiki/app-data` from the host into `/app-data` inside the container. The container is set to `restart: unless-stopped`, so Docker will bring it back after a reboot or crash.

### Ansible Playbook (`otterwiki.yml`)

The playbook targets `hosts: orin-nano` and runs with `become: true` (root). It performs these tasks in order:

- **Install `docker-compose-v2`** via apt (cached for 1 hour).
- **Create directories** `/opt/otterwiki` and `/opt/otterwiki/app-data` owned by `maynard` with mode `2775` (setgid ensures new files inherit the group).
- **Deploy the compose file** to `/opt/otterwiki/docker-compose.yml` with mode `0664`.
- **Ensure Docker is enabled and running** via systemd.
- **Bring the stack up** with `docker compose up -d --remove-orphans`.
- **Enforce recursive ownership** on `app-data` to `maynard:maynard`.

A handler named `Recreate OtterWiki container` fires `docker compose up -d --force-recreate` whenever the compose file changes, ensuring config edits take effect immediately.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
Browser → wiki.home:8080 → Docker port map → container:80 (OtterWiki)
                                                    ↓
                                         /app-data (bind mount)
                                                    ↓
                                    /opt/otterwiki/app-data (host disk)
```

All wiki content lives on the host filesystem under `/opt/otterwiki/app-data`. The container writes to `/app-data`, which is the same directory via bind mount. This means you can back up, rsync, or inspect the wiki data without touching Docker internals.

### Migration Procedure

If you need to move OtterWiki to a new node, follow the runbook in `migrate-otterwiki.md`:

1. **Stop** the container on the source node:
   ```bash
   docker-compose -f /opt/otterwiki/docker-compose.yml down
   ```

2. **Sync data** with rsync, preserving UIDs:
   ```bash
   rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ \
     user@target-node:/opt/otterwiki/app-data/
   ```

3. **Update playbooks** — change `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml` to the new node. Verify with:
   ```bash
   ansible-playbook -i ~/homelab-iac/inventory.ini \
     ~/homelab-iac/playbooks/otterwiki.yml --check --diff
   ```

4. **Verify** that `http://wiki.home` loads pages and logins correctly, then clean up the old host.

### Key Ports and Services on orin-nano

OtterWiki coexists with other Tier-0 sidecars on orin-nano. The port map below shows how traffic is segregated:

| Service | Port | Purpose |
|---|---|---|
| OtterWiki | 8080 | Wiki web UI |
| STT sidecar | 8001 | Speech-to-text (Whisper) |
| TTS sidecar | 8880 | Text-to-speech (Kokoro) |
| Qdrant | 6333 | Vector DB for RAG |
| RAG API | 8002 | Retrieval-augmented generation |

Each service runs independently. OtterWiki has no dependency on the AI sidecars, but the RAG pipeline indexes wiki content, so keeping the wiki available ensures the knowledge base stays current for retrieval queries.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:26 PM EST.*
