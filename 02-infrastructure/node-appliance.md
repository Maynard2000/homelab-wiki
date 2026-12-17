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
| Security | `openssl`, `sudo` |
| Filesystem | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Utilities | `bash`, `curl`, `git` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, SSH scripts).

### OpenRC Services

Because the node uses OpenRC rather than `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers include** — ensures the `/etc/sudoers.d` drop-in directory is referenced in the main sudoers file, validated with `visudo -cf`.
3. **Sudoers drop-in** — writes `/etc/sudoers.d/wheel` with passwordless sudo rules for `maynard` and `wheel`.
4. **Service enablement** — loops over `sshd`, `acpid`, and `syslog` to enable and start each via OpenRC.

### Ports & Network

No services are currently registered in the node's profile with defined ports. The `dnsmasq` and `iptables` packages are installed but not yet configured as managed services in the profile. When `dnsmasq` is activated, it will typically bind to **port 53** (DNS) and **port 67/68** (DHCP). These should be verified as available before enabling.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is listed as a valid node selection for new services. The standard procedure applies: select the node, prepare a service directory under `/opt/<service>`, and deploy. However, any service deployed here must use **OpenRC init scripts** rather than `systemd` unit files, which is a critical difference from the rest of the cluster.

### Drift & Status

The node reports **zero drift**—defined state matches detected state exactly. Both `defined` and `detected` roles are `diskless-alpine-node`, and both statuses are `active`. The `seaweedfs-volume` role remains in `future` state and is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that lets the OS manage power events like button presses and thermal alerts. `acpid` is the daemon that listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on musl libc and BusyBox. Known for its small footprint, making it ideal for containers and minimal appliances. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage systems over SSH. No agent is required on the target node. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System. Translates domain names (like `wiki.home`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **drift** | The difference between a node's defined (intended) configuration and its detected (actual) configuration. Zero drift means the node matches its declared state. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. It is an alternative to `systemd`, using `rc-service` and `rc-update` for management. |
| **SSH** | Secure Shell. A cryptographic protocol for remote terminal access. `openssh` provides the server (`sshd`) and client components. |
| **sudo** | "Superuser Do." Allows permitted users to run commands as root or other users. Configured via `/etc/sudoers` and drop-in files in `/etc/sudoers.d`. |
| **systemd** | The init system and service manager used by most mainstream Linux distributions. Uses unit files (`.service`) for service definitions. Not used on `appliance`. |
| **wheel group** | A Unix group traditionally granted administrative (sudo) privileges. On this node, all `wheel` members have passwordless sudo. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:06 AM EST.*
