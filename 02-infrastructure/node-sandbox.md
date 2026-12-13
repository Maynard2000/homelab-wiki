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
          overlayroot_cfgdisk="disabled"
          overlayroot="{{ overlay_mode }}"

    - name: Rebuild initramfs so overlayroot hook is active at boot
      ansible.builtin.command: update-initramfs -u
```

### USB SSD Storage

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
```

### Services & Containers

The `enable_sandbox_services.yml` playbook configures and starts services and containers:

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

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Nginx**: Port 8088
- **Samba**: Port 445
- **Kanban Web Service**: Port 8088

### systemd

- **overlayroot**: Ensures the root filesystem is writable in tmpfs mode.
- **docker.service**: Manages Docker containers.
- **smbd.service**: Manages Samba file sharing.

### Playbooks

- **sandbox-immutable.yml**: Configures the immutable root filesystem.
- **setup_sandbox_ssd.yml**: Formats and mounts the USB SSD.
- **enable_sandbox_services.yml**: Configures and starts services and containers.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **overlayroot**: A package that allows for an immutable root filesystem by creating a writable overlay on top of a read-only base image.
- **tmpfs**: Temporary file storage in memory, which is faster than disk storage but loses data on reboot.
- **USB SSD**: A solid-state drive connected via USB, providing fast storage and durability.
- **Docker**: A platform for developing, shipping, and running applications in containers.
- **Samba**: A software suite that provides file and print services over a network using the SMB/CIFS protocol.
- **systemd**: A system and service manager for Linux operating systems.

These components and configurations ensure that the sandbox node is a robust and isolated environment for testing and development in the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 10:39 AM EST.*
