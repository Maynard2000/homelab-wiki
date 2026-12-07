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
4. **Ensures Docker is enabled and running** via systemd.
5. **Brings the stack up** with `docker compose up -d --remove-orphans`, skipping execution in check mode.
6. **Enforces recursive ownership** on the app-data directory to guarantee no permission drift.

### Pi-hole Dependency

The `pihole.yml` playbook references the orin-nano node's IP as an upstream DNS target. If OtterWiki's host node changes, the upstream IP in `pihole.yml` must be updated in lockstep to keep DNS resolution for `wiki.home` intact.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
Browser / wiki_write tool
        │
        ▼
  Pi-hole DNS ──► wiki.home resolves to orin-nano IP
        │
        ▼
  orin-nano :8080 ──► Docker port-map ──► container :80
        │
        ▼
  /app-data (bind mount) ◄── /opt/otterwiki/app-data (host)
        │
        ▼
  /app-data/repository  (Git-backed Markdown pages)
```

### Port and Network Wiring

| Layer | Detail |
|---|---|
| **DNS** | Pi-hole resolves `wiki.home` to the orin-nano node's IP address. |
| **Host port** | `8080` on orin-nano, mapped to container port `80`. |
| **Container network** | Default Docker bridge; no custom network defined. |

### Systemd and Process Management

OtterWiki itself does not run as a native systemd unit. Instead, the **Docker daemon** is the systemd-managed service (`systemctl enable docker`). The `restart: unless-stopped` policy in the compose file ensures Docker restarts the OtterWiki container automatically on daemon start or container crash.

### Migration Procedure

A documented runbook (`migrate-otterwiki.md`) covers moving OtterWiki between nodes in four steps:

| Step | Action | Command / Detail |
|---|---|---|
| **1. Stop source** | Prevent SQLite/Git corruption | `docker-compose -f /opt/otterwiki/docker-compose.yml down` |
| **2. Sync data** | Preserve UIDs, permissions, and hard links | `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/` |
| **3. Update IaC** | Point playbooks at new node | Edit `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`; verify with `ansible-playbook --check --diff` |
| **4. Verify & clean up** | Confirm pages load and logins work | Test `http://wiki.home`, then decommission old host |

### Handler Logic

The Ansible playbook includes a single handler — **Recreate OtterWiki container** — that fires only when the `docker-compose.yml` file content changes. It runs `docker compose up -d --force-recreate`, ensuring the container picks up any configuration changes (port mappings, environment variables, volume mounts) without manual intervention.

### Integration with Raphael Tooling

The `wiki_write` tool in the lab-runner writes Markdown pages directly into the OtterWiki repository at `/opt/otterwiki/app-data/repository`. The `_wiki_planner.py` module references OtterWiki alongside the AST Repo Mapper as a core service for automated documentation workflows, using `wiki_search` and `wiki_read` for retrieval-augmented generation context.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:14 AM EST.*
