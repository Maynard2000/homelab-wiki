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
| **Networking** | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| **Disk & FS tools** | `dosfstools`, `e2fsprogs` |
| **Python tooling** | `python3`, `py3-pip`, `py3-virtualenv` |
| **Security** | `openssl` |
| **Utilities** | `bash`, `curl`, `git`, `sudo` |

### Privilege Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` can run any command as any user without a password.
- All members of the `wheel` group inherit the same privilege.
- `requiretty` is disabled so that non-interactive sessions (e.g., Ansible, SSH scripts) work without a TTY.

All sudoers changes are validated with `visudo -cf` to prevent syntax errors from locking out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

No additional services (such as `dnsmasq` or `iptables`) are enabled by default in the current playbook. They are installed but require manual or future playbook-driven activation.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—re-running it will not duplicate packages or sudoers entries.

### Service Bringup

Per the homelab's **Service Bringup SOP**, `appliance` is listed as a valid node selection for deploying new services. The standard procedure applies:

1. **Select node** — `appliance` is chosen for lightweight infrastructure tasks.
2. **Prepare directory** — Create the service directory (e.g., `/opt/<service>`).
3. **Deploy service files** — Place configuration and unit files.
4. **Enable and start** — Use OpenRC commands (`rc-update add <service>`, `rc-service <service> start`) rather than `systemctl`.

### Key Considerations

- **No systemd units.** The `deploy_mapper.yml` pattern (which writes `.service` files to `/etc/systemd/system/`) does **not** apply to this node. OpenRC uses init scripts in `/etc/init.d/` and runlevel symlinks managed by `rc-update`.
- **Diskless design.** The node is intended to run without persistent local storage, so any service deployed here should be stateless or use remote storage (aligning with the future `seaweedfs-volume` role).
- **Port availability.** Before deploying new services, verify required ports are not in use, per the [SOP](/glossary#sop) pre-flight checklist.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that lets the OS manage power states and respond to hardware events like power button presses. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on musl libc and BusyBox, commonly used in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server, ideal for small networks and homelab use. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name specifying a host's exact location (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions, serving as an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a cryptographic protocol for securely accessing and managing remote machines. |
| **SSHD** | Secure Shell Daemon — the background service that accepts incoming SSH connections. |
| **Syslog** | The system logging facility on Linux; collects and stores log messages from the kernel and applications. |
| **TTY** | Teletypewriter — in modern Linux, refers to a text-mode terminal session. `requiretty` in sudoers forces sudo to only work from an interactive terminal. |
| **Wheel group** | A Unix group whose members are granted administrative (sudo) privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:08 AM EST.*
