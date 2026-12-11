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

The playbook targets the `orin-nano` host group and runs with `become: true` (root). It performs five key tasks:

- **Installs `docker-compose-v2`** via apt so the host can manage the stack.
- **Creates `/opt/otterwiki` and `/opt/otterwiki/app-data`** owned by `maynard` with mode `2775` (setgid ensures new files inherit the group).
- **Deploys the compose file** with the full service definition inline.
- **Ensures the Docker systemd service** is enabled and started.
- **Brings the stack up** with `docker compose up -d --remove-orphans`, and enforces recursive ownership on `app-data`.

A handler (`Recreate OtterWiki container`) fires whenever the compose file changes, running `docker compose up -d --force-recreate` to apply config updates cleanly.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
Browser → Pi-hole DNS (wiki.home → orin-nano IP)
        → orin-nano:8080 → Docker port map → container:80
        → OtterWiki reads/writes /app-data (bind mount)
        → Git repo at /app-data/repository (version history)
```

Pi-hole resolves `wiki.home` to the orin-nano node's IP. Traffic hits port 8080 on the host, which Docker forwards to port 80 inside the container. All persistent state lives on the host filesystem under `/opt/otterwiki/app-data`, making backups and migrations straightforward.

### Migration Path

If the wiki needs to move to a new node, the runbook (`migrate-otterwiki.md`) prescribes:

1. **Stop** the container on the source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync** data with `rsync -aHAX --numeric-ids` to preserve UIDs/GIDs
3. **Update** `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`
4. **Verify** with `ansible-playbook --check --diff`, then apply and confirm `http://wiki.home` loads correctly

### Key Ports and Paths

- **Host port 8080** — the only exposed port; maps to container port 80
- **`/opt/otterwiki/docker-compose.yml`** — service definition (deployed by Ansible)
- **`/opt/otterwiki/app-data/`** — persistent bind mount for wiki content and Git history
- **Docker systemd unit** — ensures the container runtime survives reboots; OtterWiki itself has no separate systemd unit (Docker's restart policy handles lifecycle)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 07:52 PM EST.*
