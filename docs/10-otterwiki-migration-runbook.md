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

The playbook targets the `orin-nano` host and runs with `become: true` (root privileges). It performs these tasks in order:

1. **Install `docker-compose-v2`** via apt.
2. **Create directories** `/opt/otterwiki` and `/opt/otterwiki/app-data` owned by `maynard` with mode `2775`.
3. **Deploy `docker-compose.yml`** with the full service definition inline.
4. **Ensure Docker is enabled and running** via systemd.
5. **Bring the stack up** with `docker compose up -d --remove-orphans`.
6. **Enforce ownership** recursively on `app-data`.

A handler named `Recreate OtterWiki container` fires whenever the compose file changes, running `docker compose up -d --force-recreate` to apply the new config without manual intervention.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
Browser → Pi-hole DNS (wiki.home → orin-nano IP)
        → orin-nano:8080 → Docker port map → container:80
        → OtterWiki reads/writes /app-data/repository
        → persisted on host at /opt/otterwiki/app-data
```

Pi-hole resolves `wiki.home` to the orin-nano node's IP. Traffic hits port 8080 on the host, which Docker forwards to port 80 inside the container. All persistent state lives under `/opt/otterwiki/app-data` on the host filesystem, making backups and migrations straightforward.

### Migration Procedure

If orin-nano needs to be replaced or re-imaged, the runbook `migrate-otterwiki.md` provides a four-step process:

1. **Stop** the container on the source node with `docker-compose down`.
2. **Sync** `/opt/otterwiki/app-data/` to the target using `rsync -aHAX --numeric-ids` to preserve UIDs.
3. **Update** the `hosts:` field in `otterwiki.yml` and the upstream IP in `pihole.yml` to point at the new node.
4. **Verify** that `http://wiki.home` loads and logins work, then clean up the old host.

### Key Ports and Paths

- **Host port 8080** — the only exposed port; maps to container port 80.
- **`/opt/otterwiki/docker-compose.yml`** — the compose definition deployed by Ansible.
- **`/opt/otterwiki/app-data`** — bind-mounted persistent volume (Git repo, config, uploads).
- **No systemd unit** for OtterWiki itself; Docker's `restart: unless-stopped` policy handles lifecycle. The `docker.service` systemd unit must be enabled for the container to survive reboots.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:13 AM EST.*
