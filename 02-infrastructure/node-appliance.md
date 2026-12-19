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
| Networking & Security | `dnsmasq`, `iptables`, `openssl` |
| Core Utilities | `bash`, `curl`, `git`, `openssh`, `openssh-client` |
| Disk & Filesystem | `dosfstools`, `e2fsprogs` |
| Python Tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Privilege Management | `sudo` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory and deploys a dedicated sudoers fragment at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo rights. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—each task uses `state: present` or `state: started` to ensure repeatable runs without side effects.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection when deploying new services. The standard procedure applies:

1. **Select node** based on service requirements.
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure the init system.

Because `appliance` runs OpenRC, any new service deployed here requires an OpenRC init script (placed in `/etc/init.d/`) rather than a `systemd` unit file. This is a critical distinction—playbooks targeting other nodes that use `ansible.builtin.systemd` will not work on `appliance`.

### Port & Network Considerations

No services are currently registered with defined ports in the node profile. When `dnsmasq` is activated, it will bind to standard DNS ports (53/UDP, 53/TCP). Port availability should be verified before enabling any network-facing service, per the SOP pre-flight checklist.

### Drift Monitoring

The node's status is tracked across three dimensions in the profile:

| State | Value |
|---|---|
| Defined (intent) | active |
| Detected (reality) | active |
| Drift | none |

This clean state confirms the node matches its declared configuration with no divergence.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power events (sleep, shutdown on power button press). |
| **APK** | Alpine Package Keeper. The package manager used by Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System. Translates domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | The difference between a node's declared/intended configuration and its actual observed state. Zero drift means the node matches its profile exactly. |
| **Init System** | The first process (PID 1) that starts on boot and manages other services. This cluster uses `systemd` on most nodes but OpenRC on `appliance`. |
| **NOPASSWD** | A sudoers directive allowing a user to run privileged commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and Gentoo. Manages services via `rc-service` and `rc-update` commands. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files. Planned as a future role for this node. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process for performing a task—in this case, bringing up new services. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as which other users. |
| **Syslog** | The system logging service that collects and stores log messages from the OS and applications. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:57 AM EST.*
