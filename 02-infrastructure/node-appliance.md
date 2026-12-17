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
| Networking & Security | `dnsmasq`, `iptables`, `openssh`, `openssl` |
| Disk & Filesystem | `dosfstools`, `e2fsprogs` |
| Python Tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Core Utilities | `bash`, `curl`, `git`, `sudo` |
| SSH Client | `openssh-client` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory, then writes a dedicated sudoers drop-in file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo rights. The `!requiretty` default is also set to allow sudo from non-interactive sessions (e.g., Ansible tasks).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—each task uses `state: present` or `state: started` to ensure repeatable runs without side effects.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for deploying new services. The standard procedure applies:

1. **Select node** based on service requirements.
2. **Prepare directory** at `/opt/<service>` on the node.
3. **Deploy service files** and configure OpenRC init scripts (not systemd units, unlike other cluster nodes).
4. **Enable and start** via `rc-service <name> start` and `rc-update add <name> default`.

### Port & Service Registration

No services are currently registered in the node's profile (`services.defined: []`). When `dnsmasq` or `iptables` rules are activated, they should be registered in the profile YAML to maintain drift detection accuracy. Standard DNS/DHCP ports to be aware of:

| Service | Port | Protocol |
|---|---|---|
| `dnsmasq` (DNS) | 53 | UDP/TCP |
| `dnsmasq` (DHCP) | 67 | UDP |
| SSH (`sshd`) | 22 | TCP |

### Drift Status

The node reports **no drift**—defined, detected, and future states are all aligned. The `loaded_models` list is empty, consistent with its role as a lightweight infrastructure node rather than a compute or inference target.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power events (sleep, shutdown on power button). `acpid` is the daemon that listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. No agent is required on the target node. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System. Translates human-readable domain names (e.g., `pi.hole`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **Drift** | A divergence between the *defined* (desired) state and the *detected* (actual) state of a node. Zero drift means the node matches its declared configuration. |
| **NOPASSWD** | A sudoers directive that allows a user to run commands as root without entering a password. Used here for automation convenience. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`, managed via `rc-service` and `rc-update`. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process—in this case, the Service Bringup SOP for deploying new services across the cluster. |
| **sudoers** | The configuration file (`/etc/sudoers`) that defines which users may run which commands as superuser. Drop-in files in `/etc/sudoers.d` extend this configuration modularly. |
| **systemd** | The init system and service manager used by most mainstream Linux distributions (Debian, Ubuntu, Fedora). Manages services via unit files. Not used on `appliance`. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:04 AM EST.*
