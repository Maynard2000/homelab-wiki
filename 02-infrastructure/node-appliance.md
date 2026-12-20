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

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting:

- `maynard` full NOPASSWD sudo with `!requiretty`
- The `wheel` group full NOPASSWD sudo

Both files are validated with `visudo -cf` before deployment to prevent lockouts.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module with OpenRC semantics. The following core services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true`. The playbook executes in three phases:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudo configuration** — `lineinfile` and `copy` modules set up passwordless sudo for `maynard` and `wheel`.
3. **Service enablement** — `ansible.builtin.service` enables and starts `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service on this node, the standard procedure applies:

1. Select `appliance` from the inventory based on resource requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, unlike other cluster nodes).

### Port & Network Notes

No services are currently registered with defined ports in the node profile. The `dnsmasq` package is installed and ready for DNS/DHCP configuration but has no active service registration. When configuring network services, verify port availability per the SOP pre-flight checklist.

### Drift Status

The node reports **zero drift**: defined, detected, and future states are all `active`. The `diskless-alpine-node` role is both defined and detected, confirming configuration consistency.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for power management and hardware event reporting |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to network devices |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FQDN** | Fully Qualified Domain Name — complete domain name (e.g., `host.example.com`) |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, machine-readable configs |
| **NOPASSWD** | Sudo directive allowing passwordless privilege escalation |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to `systemd`) |
| **SOP** | Standard Operating Procedure — documented step-by-step process |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |
| **Sudo** | Superuser Do — grants permitted users elevated (root) privileges |
| **Syslog** | System logging standard for message tracking in Unix-like systems |
| **TLD** | Top-Level Domain — the last segment of a domain name (e.g., `.com`, `.org`) |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:14 AM EST.*
