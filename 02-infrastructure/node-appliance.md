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
| Shell & Tools | `bash`, `curl`, `git`, `sudo`, `openssl` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

### Privilege Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` and `%wheel` are granted `NOPASSWD: ALL`
- `requiretty` is disabled for `maynard` to allow non-interactive automation

All sudoers changes are validated with `visudo -cf` to prevent syntax errors from locking out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets the `appliance` host group with `become: true` for root-level access. The playbook is idempotent—re-running it will converge the node to the defined state without duplication.

**Execution flow:**

1. **Package installation** — `community.general.apk` installs all baseline packages with cache refresh.
2. **[Sudoers](/glossary#sudoers) setup** — Ensures the [drop-in](/glossary#drop-in) directory is referenced, then writes the privilege file.
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog` to enable and start each via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. When adding a service:

1. Select `appliance` as the target node based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units—this is a critical distinction from other cluster nodes).

### Port & Network Considerations

No services are currently registered in the node's profile with defined ports. When deploying `dnsmasq` or future services, verify port availability before binding. Standard DNS (53) and DHCP (67/udp) ports would be expected for `dnsmasq` usage.

### Future Role: SeaweedFS Volume

The node has a planned future role as a `seaweedfs-volume` node. This would involve deploying SeaweedFS volume server components for distributed object storage. No services are currently defined or detected for this role—it remains in the `future` state and is excluded from drift calculations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power events (sleep, shutdown buttons, thermal events). |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System. Translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | A state where a node's actual configuration diverges from its defined intent. "No drift" means the node matches its declared profile exactly. |
| **FQDN** | Fully Qualified Domain Name. The complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init system** | The first process started at boot that manages all other processes. This node uses OpenRC; most others use systemd. |
| **IP** | Internet Protocol. The addressing system (e.g., `192.168.1.x`) that identifies devices on a network. |
| **iptables** | A user-space utility for configuring Linux kernel packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to systemd. |
| **SeaweedFS** | A distributed file system optimized for storing large amounts of small files. Planned as a future role for this node. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process for performing a task consistently. |
| **SSH** | Secure Shell. A protocol for encrypted remote terminal access to a machine. |
| **sudo** | Superuser Do. A program that grants permitted users temporary root-level privileges. |
| **syslog** | The system logging service that collects and stores log messages from the OS and applications. |
| **TLD** | Top-Level Domain (not used here, but listed for reference). |
| **TLA** | Three-Letter Acronym. A shorthand term formed from the initial letters of a phrase (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:51 AM EST.*
