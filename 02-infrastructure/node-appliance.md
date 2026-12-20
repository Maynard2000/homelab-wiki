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
| Disk & FS tools | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### User & Privilege Configuration

The playbook configures the `maynard` user for passwordless sudo access, which is essential for remote automation. It ensures two things:

1. **`/etc/sudoers`** includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** grants `maynard` and the `wheel` group full `NOPASSWD: ALL` sudo privileges, with `!requiretty` to allow non-interactive sessions.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which abstracts the init system. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for Ansible and admin |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—running it repeatedly will converge the node to the defined state without side effects.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new services. The standard procedure applies:

1. **Select node** — `appliance` is chosen for lightweight infrastructure tasks.
2. **Prepare directory** — Create the service directory (e.g., `/opt/<service>`).
3. **Deploy service files** — On this node, service units use **OpenRC** conventions (`/etc/init.d/` scripts or OpenRC `.conf` files), not `systemd` unit files.
4. **Enable and start** — Use `rc-service <name> start` and `rc-update add <name> default`.

> **Important:** Do not use `systemctl` on this node. The `deploy_mapper.yml` playbook pattern (which writes `/etc/systemd/system/` unit files) does **not** apply to `appliance`.

### Ports

No services are currently registered in the node profile with defined ports. The installed `dnsmasq` will use standard ports **53** (DNS) and **67/68** (DHCP) when activated. `iptables` operates at the kernel level and does not bind a user-space port.

### Drift Monitoring

The node's status is tracked in `profile_infra.yaml` under the `appliance` key. Current state:

- **Defined:** active
- **Detected:** active
- **Drift:** none

The node is in full alignment with its declared intent. Any future role additions (such as `seaweedfs-volume`) will be reflected here once provisioned.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that lets the OS manage power events like sleep, shutdown, and thermal alerts. |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices joining a network. |
| **DNS** | Domain Name System. Translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **FQDN** | Fully Qualified Domain Name. The complete domain name specifying a host's exact location (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code. Managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SOP** | Standard Operating Procedure. A documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell. A protocol for securely accessing and managing remote machines over a network. |
| **Sudo** | "Superuser Do." Allows permitted users to run commands with root (administrator) privileges. |
| **Systemd** | The default init system and service manager on most modern Linux distributions. Uses unit files for service management. |
| **TLA** | Three-Letter Acronym. An abbreviation formed from the initial letters of each word (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:34 PM EST.*
