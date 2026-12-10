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

The `docker-compose.yml` defines a single service called `otterwiki`. It pulls the `redimp/otterwiki:2` image, maps host port 8080 to the container's internal port 80, and bind-mounts `/opt/otterwiki/app-data` from the host into `/app-data` inside the container. The container is set to `restart: unless-stopped`, so Docker will bring it back after a reboot or crash without manual intervention.

### Ansible Playbook (`otterwiki.yml`)

The playbook targets `hosts: orin-nano` and runs with `become: true` (root). It performs five key tasks:

- **Installs `docker-compose-v2`** via apt (with a 1-hour cache window).
- **Creates directories** `/opt/otterwiki` and `/opt/otterwiki/app-data` owned by `maynard:maynard` with mode `2775` (setgid ensures new files inherit the group).
- **Deploys the compose file** inline (content is templated directly in the playbook, not pulled from a separate file).
- **Ensures Docker is enabled and running** via systemd.
- **Brings the stack up** with `docker compose up -d --remove-orphans`, then recursively enforces ownership on `app-data`.

A handler named `Recreate OtterWiki container` fires whenever the compose file changes, running `docker compose up -d --force-recreate` to apply config updates with zero manual steps.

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

All wiki content lives on the host filesystem. The container never writes to its own overlay layer—everything persists through the bind mount.

### Migration Procedure

If you ever need to move OtterWiki to a new node, the runbook prescribes four steps:

1. **Stop** the container on the source node:
   ```bash
   docker-compose -f /opt/otterwiki/docker-compose.yml down
   ```

2. **Sync data** with rsync, preserving UIDs and permissions:
   ```bash
   rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ \
     user@target-node:/opt/otterwiki/app-data/
   ```

3. **Update Ansible inventory** — change `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml` to point at the new node. Validate with:
   ```bash
   ansible-playbook -i ~/homelab-iac/inventory.ini \
     ~/homelab-iac/playbooks/otterwiki.yml --check --diff
   ```

4. **Verify** that `http://wiki.home` loads pages and logins correctly, then clean up the old host.

### Key Ports and Endpoints

- **8080/tcp** on `orin-nano` — the only exposed port; serves the wiki UI and API.
- No other services depend on OtterWiki's port; Pi-hole DNS resolves `wiki.home` to the node's IP, and a reverse proxy (if present) forwards traffic to `localhost:8080`.

### Systemd Interaction

OtterWiki itself does not run as a native systemd unit. Instead, the playbook ensures the **Docker daemon** (`docker.service`) is enabled and started. Docker's own restart policy (`unless-stopped`) handles container lifecycle after boot.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:07 PM EST.*
