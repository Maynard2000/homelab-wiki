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

The playbook configures a dedicated user account `maynard` with full passwordless sudo access. It also grants the `wheel` group the same privilege level. The sudoers configuration is written to `/etc/sudoers.d/wheel` with mode `0440` and validated via `visudo -cf` to prevent syntax errors. The `!requiretty` default is set for `maynard` to allow non-interactive sudo usage from scripts and Ansible tasks.

### OpenRC Services

The playbook enables and starts three essential OpenRC services on boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are managed via `ansible.builtin.service` with `enabled: true` and `state: started`, ensuring they survive reboots.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook targeting `hosts: appliance` with `become: true` for root-level operations. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers include** — ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory via `lineinfile`.
3. **Sudoers drop-in** — writes the `wheel` sudoers file with passwordless access for `maynard` and `%wheel`.
4. **Service enablement** — loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection when deploying new services that require minimal resources. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), and deploy. However, since `appliance` uses OpenRC rather than `systemd`, any new service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than systemd `.service` units. This is a critical operational distinction—standard systemd-based playbooks from the rest of the cluster will not work here without adaptation.

### Ports & Network

No services are currently registered with defined ports in the node profile. The installed `dnsmasq` package, when activated, would typically bind to port `53` (DNS) and optionally `67` (DHCP). The `iptables` package provides kernel-level packet filtering but does not bind a port itself. Any future service deployment should verify port availability per the SOP pre-flight checklist.

### Drift Status

The node reports **zero drift**: defined state, detected state, and future state all align at `active`. No loaded models are present, consistent with its role as a lightweight infrastructure node rather than a compute or inference target.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power events like sleep, shutdown, and thermal alerts. |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node. Zero drift means the node matches its declared configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init system** | The first process started at boot that manages all other processes. This cluster uses `systemd` on most nodes but OpenRC on `appliance`. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **Sudoers** | The configuration file(s) that define which users can run commands as root or other users, and under what conditions. |
| **Wheel group** | A Unix group traditionally reserved for privileged users. On this node, membership grants passwordless sudo. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:53 AM EST.*
