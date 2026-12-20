# Compute Node: appliance

## Purpose & Architecture

The `appliance` node is a lightweight, diskless Alpine Linux machine within the homelab cluster. It fulfills a focused operational niche: providing essential infrastructure services—specifically DNS/DHCP resolution via `dnsmasq` and packet filtering via `iptables`—while maintaining a minimal footprint. The node is intentionally designed to be always-on and resource-efficient, making it ideal for foundational network tasks that demand high availability without heavy compute overhead.

Architecturally, the node diverges from the rest of the cluster in two key ways. First, it runs **Alpine Linux**, a security-oriented, minimal distribution that reduces attack surface and resource consumption. Second, it uses **OpenRC** as its init system rather than `systemd`, which is standard on the other nodes. This distinction requires separate service management workflows and is reflected in the Ansible automation.

The node is currently registered and active with no configuration drift. Its defined role is `diskless-alpine-node`, and it has a planned future role as a `seaweedfs-volume` node for distributed storage. No services are currently registered in the profile, though `dnsmasq` and `iptables` are installed and available for use.

---

## Configuration & Components

### Node Profile

| Property | Value |
|---|---|
| Hostname | `appliance` |
| Defined role | `diskless-alpine-node` |
| Future role | `seaweedfs-volume` |
| OS | Alpine Linux |
| Init system | OpenRC |
| Status | active, no drift |
| Registered services | none |

### Installed Packages

The `appliance.yml` Ansible playbook provisions the node using `community.general.apk` to install a curated set of baseline packages. These packages are grouped by function below:

| Category | Packages |
|---|---|
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Storage & FS | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management follows the `ansible.builtin.service` module with OpenRC semantics. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—each task uses `state: present` or `state: started` to ensure repeatable runs without drift.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service on this node, note the following:

1. **Directory preparation:** Create the service directory (e.g., `/opt/<service>`) on the node.
2. **Init system:** Use OpenRC service scripts (`/etc/init.d/`) rather than `systemd` unit files. The standard `deploy_mapper.yml` pattern (which writes `.service` files to `/etc/systemd/system/`) does **not** apply here.
3. **Port availability:** Verify required ports are free before deployment. No services are currently registered, so the port space is wide open.

### Inventory & Drift

The node's inventory entry confirms it is `registered: true` with `drift: none`. Both the defined and detected roles match (`diskless-alpine-node`), meaning the live system is in sync with the declared intent. The `future` role of `seaweedfs-volume` is excluded from drift calculations per the profile's state semantics.

### Future Considerations

When the `seaweedfs-volume` role is activated, the node will need additional packages (SeaweedFS binaries, FUSE support) and a new OpenRC service script for the volume server process. The diskless nature of the node should be revisited—SeaweedFS volumes typically require persistent storage, which may conflict with the current diskless design.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that lets the OS manage power events like sleep, shutdown, and thermal alerts. The `acpid` daemon listens for these hardware signals. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on `musl libc` and `busybox`. Known for its small size (~5 MB base) and minimal attack surface. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage remote machines over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System. Translates human-readable domain names (e.g., `homelab.local`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelabs where a full BIND or ISC DHCP setup would be overkill. |
| **Drift** | The difference between a node's *defined* state (what the operator intends) and its *detected* state (what's actually running). Zero drift means the system matches the declared configuration. |
| **FUSE** | Filesystem in Userspace. Allows non-root programs to create and mount filesystems without kernel module changes. |
| **Iptables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). Controls incoming/outgoing network traffic. |
| **NOPASSWD** | A sudoers directive that allows a user to run commands as root without entering a password. Common in automation but a security trade-off. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd`, it manages services via scripts in `/etc/init.d/`. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files. Often used for object storage with S3-compatible APIs. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process for completing a task—in this case, bringing up new services on cluster nodes. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. Drop-in files in `/etc/sudoers.d/` extend it modularly. |
| **Syslog** | The system logging facility on Unix/Linux. The `syslog` daemon collects log messages from the kernel and applications. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:15 AM EST.*
