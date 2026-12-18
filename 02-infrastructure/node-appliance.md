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
| Security | `openssl` |
| System utilities | `bash`, `curl`, `git`, `sudo` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory and deploys a drop-in file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via `ansible.builtin.service` with OpenRC semantics. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook targeting `hosts: appliance` with `become: true`. The playbook executes four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers include** — ensures `/etc/sudoers` references `/etc/sudoers.d` using `lineinfile` with `visudo` validation.
3. **Sudoers drop-in** — copies the wheel/maynard NOPASSWD config to `/etc/sudoers.d/wheel` with mode `0440` and `visudo` validation.
4. **Service enablement** — loops over `sshd`, `acpid`, and `syslog`, enabling and starting each via OpenRC.

### Service Bringup

Per the Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), and deploy. However, since `appliance` runs OpenRC, any new service unit must use an OpenRC init script rather than a `systemd` unit file. The deploy mapper playbook (`deploy_mapper.yml`) generates `systemd` units and is **not applicable** to this node.

### Ports

No services are currently registered with defined ports in the node profile. The `dnsmasq` service, when activated, would typically bind to port `53` (DNS) and/or `67` (DHCP). The `iptables` rules operate at the kernel level and do not require a dedicated port.

### Drift Status

The node reports **no drift**: defined, detected, and future states are all consistent. The defined role `diskless-alpine-node` matches the detected role, and the future role `seaweedfs-volume` is planned but not yet active.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events like power button presses. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server commonly used on small networks. |
| **IPTABLES** | A user-space utility for configuring Linux kernel packet filtering, NAT, and firewall rules. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others, serving the same role as `systemd` but with different syntax and service file formats. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task. |
| **SSH / SSHD** | Secure Shell — a protocol for encrypted remote terminal access. `sshd` is the server daemon that accepts incoming SSH connections. |
| **Sudoers** | The configuration file (`/etc/sudoers`) and drop-in directory (`/etc/sudoers.d/`) that define which users may run which commands as superuser. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files, planned as a future role for this node. |
| **Drift** | A divergence between the defined (intended) configuration and the detected (actual) state of a node. Zero drift means the node matches its declared configuration exactly. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:46 AM EST.*
