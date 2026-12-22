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
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client`, `openssl` |
| Shell & Tools | `bash`, `curl`, `git`, `sudo` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Configuration

The playbook configures the `maynard` user and the `wheel` group with passwordless sudo access. It also ensures that `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` can run any command as any user without a password.
- All members of the `wheel` group inherit the same privilege.
- `requiretty` is disabled for `maynard` to allow non-interactive automation.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module with OpenRC semantics. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers directory** — ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`.
3. **Sudoers drop-in** — writes `/etc/sudoers.d/wheel` with passwordless sudo rules for `maynard` and `wheel`.
4. **Service enablement** — enables and starts `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies: select the node, prepare a directory under `/opt/<service>`, deploy secrets, and configure the service. However, because `appliance` runs OpenRC, any new service unit must be written as an OpenRC init script rather than a `systemd` unit file. This is a critical distinction—do not use `ansible.builtin.systemd` on this node.

### Ports & Network

No services are currently registered with defined ports in the node profile. The installed `dnsmasq` package, when activated, will bind to the standard DNS port (53) and DHCP port (67/68). The `iptables` package provides packet filtering but does not bind a port itself. Any future service deployment should verify port availability per the SOP pre-flight checklist.

### Future Role: SeaweedFS Volume

The node has a planned future role as a `seaweedfs-volume` node. This would involve deploying SeaweedFS volume server software to provide distributed object storage across the cluster. No services, ports, or units are defined for this role yet.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power, sleep, and hardware events. The `acpid` daemon listens for these events. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **Drift** | A mismatch between the *defined* (intended) configuration and the *detected* (actual) state of a node. `appliance` currently has no drift. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init System** | The first process started at boot that manages all other processes. `appliance` uses OpenRC; most other nodes use `systemd`. |
| **NOPASSWD** | A sudoers directive allowing a user to run privileged commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. It manages services via runscripts, not unit files. |
| **SeaweedFS** | A distributed file system optimized for small files, often used for object storage in homelab clusters. Planned as a future role for `appliance`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The Service Bringup SOP governs how new services are deployed across the cluster. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as which other users. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Uses `.service` unit files. Not used on `appliance`. |
| **VRAM** | Video RAM — memory on a GPU. Relevant to the SOP's pre-flight checklist for GPU-accelerated services. |
| **Wheel Group** | A Unix group traditionally granted administrative privileges. On `appliance`, it has passwordless sudo access. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:51 PM EST.*
