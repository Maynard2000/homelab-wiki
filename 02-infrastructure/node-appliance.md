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
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Security | `openssl`, `sudo` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Utilities | `bash`, `curl`, `git` |

### Sudo & Access Control

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` and `%wheel` members receive `NOPASSWD: ALL` sudo access.
- `requiretty` is disabled for `maynard` to allow non-interactive automation.

All sudoers files are validated with `visudo -cf` before deployment to prevent lockouts.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true`. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers include** — ensures the `#includedir` directive exists in `/etc/sudoers`.
3. **Sudoers drop-in** — deploys `/etc/sudoers.d/wheel` with passwordless sudo rules.
4. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` from the inventory based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, unlike other cluster nodes).
4. Enable and start the service via `rc-service` or the Ansible `service` module.

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` and `iptables` packages are installed but not yet configured as managed services in the profile. When brought online, `dnsmasq` would typically bind to port **53** (DNS) and optionally **67/68** (DHCP). Port availability should be verified before deployment per the SOP.

### Drift & State

The node's status is clean: `defined: active`, `detected: active`, `drift: none`. No loaded models or running services are detected beyond the baseline OpenRC services. The future `seaweedfs-volume` role is planned but excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events like power button presses. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | The difference between the defined (intended) state and the detected (actual) state of a node. Zero drift means the node matches its configuration exactly. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init system** | The first process started at boot that manages all other processes. This cluster uses `systemd` on most nodes but `OpenRC` on `appliance`. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files. Planned as a future role for this node. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **Sudoers** | The configuration file(s) that control which users can run which commands as superuser (root). |
| **Syslog** | The system logging facility. On Alpine, the `syslog` service collects and stores log messages from the OS and applications. |
| **TTL** | Time To Live — in DNS, the duration a cached record remains valid before expiration. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:51 PM EST.*
