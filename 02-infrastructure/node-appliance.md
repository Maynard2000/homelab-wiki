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

The playbook configures a dedicated user account `maynard` with full passwordless sudo access. It also grants the `wheel` group the same privilege level. The sudoers configuration is split into two layers:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants `maynard` and `%wheel` members `NOPASSWD: ALL` with `!requiretty` to support non-interactive automation.

### OpenRC Services

Because the node runs OpenRC instead of `systemd`, service management uses the `ansible.builtin.service` module (which delegates to OpenRC on Alpine). The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets the `appliance` host group with `become: true` for root-level operations. The playbook executes four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers directory inclusion** — ensures `/etc/sudoers.d` is referenced in the main sudoers file.
3. **Privilege grants** — deploys the `/etc/sudoers.d/wheel` drop-in for passwordless sudo.
4. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. When deploying a service here, the standard procedure applies:

1. Select `appliance` as the target node based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, unlike other cluster nodes).

### Port & Network Notes

No services are currently registered in the node profile with defined ports. The `dnsmasq` service (DNS/DHCP) would typically bind to ports **53** (DNS) and **67/68** (DHCP), while `iptables` operates at the kernel netfilter layer. These are available for use but not formally declared in the profile at this time.

### Drift Status

The node reports **zero drift**—defined state matches detected state. Both `diskless-alpine-node` roles are confirmed as detected. The `seaweedfs-volume` future role remains planned and is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for managing power events like sleep buttons and thermal alerts. |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux (similar to `apt` on Debian). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | A mismatch between the *defined* (intended) configuration and the *detected* (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix. |
| **Init system** | The first process started at boot that manages all other services (e.g., `systemd`, `OpenRC`). |
| **Netfilter** | The kernel-level packet filtering framework in Linux that `iptables` configures. |
| **OpenRC** | A dependency-based init system used by Alpine Linux, an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task. |
| **Sudoers** | The configuration file(s) that define which users can run commands as root or other users. |
| **TTLA** | Three-Letter Acronym — a shorthand abbreviation of exactly three letters (e.g., DNS, DHCP). |
| **Wheel group** | A Unix group traditionally reserved for privileged users; on this node, granted full sudo access. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:31 AM EST.*
