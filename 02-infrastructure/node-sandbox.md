# Compute Node: sandbox

## Purpose & Architecture

The **sandbox** node is a Debian-based Raspberry Pi designed for staging and CI/CD environments. Its key architectural features include:

1. **Immutable Root Filesystem**: The root filesystem is ephemeral and resets on reboot, ensuring that all changes are discarded. This is achieved using `overlayroot` in tmpfs mode, with persistent data stored on an externally attached USB SSD.

2. **Persistent Storage**: A USB-attached SSD (ASMedia `174c:55aa`) is formatted as ext4 and mounted at `/mnt/ssd`. This allows for persistent storage of data that needs to survive reboots.

3. **Overlayroot**: The `overlayroot` package is used to create a writable overlay on top of a read-only base image. This setup ensures that the OS remains unchanged between reboots, making it ideal for testing and development.

4. **Roles**: The node is configured with specific roles, including `staging-worker`, `ci-sandbox`, and `immutable-debian-sandbox`, each serving a distinct purpose in the homelab environment.

## Configuration & Components

### Immutable Root Filesystem

The `sandbox-immutable.yml` playbook configures the immutable root filesystem using `overlayroot`:

```yaml
- name: Configure immutable tmpfs overlayroot on Debian sandbox
  hosts: sandbox
  become: true
  vars:
    overlay_mode: "tmpfs:size=1536m"
  tasks:
    - name: Install overlayroot package
      ansible.builtin.apt:
        name: overlayroot
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Configure /etc/overlayroot.conf
      ansible.builtin.copy:
        dest: /etc/overlayroot.conf
        owner: root
        group: root
        mode: "0644"
        content: |
          # Managed by ~/homelab-iac/playbooks/sandbox-immutable.yml
          # Reboot resets all root filesystem changes back to clean base image.
          # To update base OS: run with -e overlay_mode=disabled, reboot, patch, and re-enable.
          overlayroot_cfgdisk="disabled"
          overlayroot="{{ overlay_mode }}"
      register: overlay_cfg

    - name: Rebuild initramfs so overlayroot hook is active at boot
      ansible.builtin.command: update-initramfs -u
      when: overlay_cfg.changed and not ansible_check_mode
      changed_when: true
```

### Persistent Storage

The `setup_sandbox_ssd.yml` playbook formats and mounts the USB SSD:

```yaml
- name: Format & Persist USB SSD on Immutable Sandbox Pi
  hosts: sandbox
  become: true
  vars:
    ssd_part: /dev/sda1
    mount_point: /mnt/ssd

  tasks:
    - name: Format /dev/sda1 as ext4 (ee-ssd, nodiscard)
      community.general.filesystem:
        fstype: ext4
        dev: "{{ ssd_part }}"
        opts: -L ee-ssd -E nodiscard
        force: true

    - name: Create /mnt/ssd mount directory in active overlay
      ansible.builtin.file:
        path: "{{ mount_point }}"
        state: directory
        mode: "0755"

    - name: Mount /dev/sda1 to /mnt/ssd immediately
      ansible.posix.mount:
        path: "{{ mount_point }}"
        src: LABEL=ee-ssd
        fstype: ext4
        opts: defaults,noatime,nofail
        state: mounted

    - name: Persist mount point & fstab entry inside read-only rootfs
      ansible.builtin.shell: |
        overlayroot-chroot /bin/bash -c '
          mkdir -p {{ mount_point }}
          grep -q "LABEL=ee-ssd" /etc/fstab || echo "LABEL=ee-ssd {{ mount_point }} ext4 defaults,noatime,nofail 0 2" >> /etc/fstab
        '
      args:
        executable: /bin/bash
```

### Services

The `enable_sandbox_services.yml` playbook enables and starts necessary services:

```yaml
- name: Enable Docker & Samba Services Permanently on Sandbox
  hosts: sandbox
  become: true
  vars:
    ssd_dir: /mnt/ssd

  tasks:
    - name: Enable docker and smbd inside read-only rootfs
      ansible.builtin.shell: |
        overlayroot-chroot /bin/bash -c '
          systemctl enable docker.service smbd.service
        '
      args:
        executable: /bin/bash

    - name: Start docker and smbd services now
      ansible.builtin.service:
        name: "{{ item }}"
        state: started
        enabled: true
      loop:
        - docker
        - smbd

    - name: Start ee-kanban-web container
      ansible.builtin.command:
        cmd: docker compose up -d
        chdir: "{{ ssd_dir }}/ee-kanban"
      changed_when: false
```

### Networking

The `deploy_ee_kanban_sandbox.yml` playbook configures Samba and a web server:

```yaml
- name: Configure Authenticated Samba & Web Server on Sandbox
  hosts: sandbox
  become: true
  vars:
    workspace_dir: /srv/ee-workspace
    web_port: 8088

  tasks:
    - name: Configure authenticated Samba share for maynard
      ansible.builtin.blockinfile:
        path: /etc/samba/smb.conf
        marker: "# {mark} ANSIBLE MANAGED EE-WORKSPACE"
        block: |
          [ee-workspace]
             path = {{ workspace_dir }}
             browseable = yes
             writable = yes
             guest ok = no
             valid users = maynard
             force user = maynard
             create mask = 0664
             directory mask = 0775
      notify: Restart smbd

    - name: Create systemd static web service for Kanban HTML
      ansible.builtin.copy:
        dest: /etc/systemd/system/ee-kanban-web.service
        mode: "0644"
        content: |
          [Unit]
          Description=EE Kanban Static Web Server
          After=network.target

          [Service]
          User=maynard
          WorkingDirectory={{ workspace_dir }}/web
          ExecStart=/usr/bin/python3 -m http.server {{ web_port }}
          Restart=always

          [Install]
          WantedBy=multi-user.target
      notify: Reload and start web

  handlers:
    - name: Restart smbd
      ansible.builtin.service:
        name: smbd
        state: restarted

    - name: Reload and start web
      ansible.builtin.systemd:
        name: ee-kanban-web
        enabled: true
        state: restarted
        daemon_reload: true
```

## Deployment/wiring (ports, systemd, playbooks)

### Ports

- **8088**: Static web server for Kanban HTML
- **445**: Samba file sharing

### systemd

- `overlayroot.service`: Manages the overlayroot filesystem
- `docker.service`: Manages Docker containers
- `smbd.service`: Manages Samba file sharing
- `ee-kanban-web.service`: Manages the static web server for Kanban HTML

### Playbooks

- `sandbox-immutable.yml`: Configures the immutable root filesystem
- `setup_sandbox_ssd.yml`: Formats and mounts the USB SSD
- `enable_sandbox_services.yml`: Enables and starts necessary services
- `deploy_ee_kanban_sandbox.yml`: Configures Samba and a web server

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **overlayroot**: A tool that allows creating a writable overlay on top of a read-only root filesystem, enabling immutable base images.
- **tmpfs**: A temporary filesystem that stores data in memory, providing fast access but losing data on reboot.
- **ext4**: A widely used file system for Linux, known for its reliability and performance.
- **Samba**: A software suite that provides file and print services over a network using the SMB/CIFS protocol.
- **Docker**: A platform that uses OS-level virtualization to package and run applications inside lightweight, portable containers.
- **systemd

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:22 PM EST.*
