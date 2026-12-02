# Migrate OtterWiki

## Step 1: Stop Container on Source
Run the following command on the source node to stop the OtterWiki container:

```bash
docker-compose -f /opt/otterwiki/docker-compose.yml down
```

## Step 2: Sync Data with rsync
Use `rsync` to sync the `/opt/otterwiki/app-data/` directory to the target node, preserving container UIDs and group permissions:

```bash
rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/
```

## Step 3: Update Ansible Playbooks
Update the `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml` with the new target node's IP. Verify the changes with:

```bash
ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml --check --diff
```

## Step 4: Verify and Clean Up
After applying the playbooks, verify that `http://wiki.home` loads pages and logins correctly. Once verified, you can clean up the old host.
