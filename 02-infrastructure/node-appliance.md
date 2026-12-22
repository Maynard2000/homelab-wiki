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
| Networking & Firewall | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Disk & Filesystem | `dosfstools`, `e2fsprogs` |
| Python Tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security & Crypto | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### Privilege Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group by writing a dedicated file to `/etc/sudoers.d/wheel`. It also ensures that `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive so that drop-in sudoers fragments are honored. Both operations are validated with `visudo -cf` to prevent syntax errors from locking out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which abstracts the init system. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—every task uses `state: present` or `state: started`, making it safe to re-run without side effects.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on resource requirements (the `appliance` node suits lightweight, always-on infrastructure services).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure OpenRC init scripts (not `systemd` units, unlike other cluster nodes).
4. **Verify port availability** before binding.

### Key Considerations

- **No systemd units.** Service unit files must use OpenRC init script format (`/etc/init.d/<service>`), not `.service` files under `/etc/systemd/system/`.
- **Diskless operation.** The node runs without persistent local storage, so any stateful service must write to a remote mount or operate entirely in memory.
- **Future seaweedfs role.** When the `seaweedfs-volume` role is activated, the node will participate in distributed storage, requiring additional network ports and volume mount configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that lets the OS manage power events like sleep, shutdown, and thermal alerts. The `acpid` daemon listens for these hardware events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on `musl libc` and `busybox`. It's widely used in containers and minimal deployments due to its small size and reduced attack surface. |
| **Ansible** | An automation tool that configures and manages machines using YAML-based playbooks. It communicates over SSH and is agentless—no software needs to be installed on target nodes beyond SSH. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. `dnsmasq` can serve as a lightweight DHCP server. |
| **DNS** | Domain Name System. Translates human-readable domain names (like `example.com`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and caching. |
| **DNSMASQ** | A compact tool that provides DNS forwarding, DHCP, and TFTP services in a single daemon. Ideal for small networks or homelab use where a full-featured DNS server would be overkill. |
| **Drift** | In this homelab's context, drift means the actual state of a node differs from its defined intent in the profile. "No drift" means the node matches its declared configuration exactly. |
| **Iptables** | A user-space utility for configuring the Linux kernel's packet filtering rules. It controls incoming, outgoing, and forwarded network traffic—acting as the node's firewall. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other Gentoo-derived distributions. It manages system services and runlevels, serving the same role as `systemd` but with a different syntax and tooling. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process for completing a task—in this case, the homelab's procedure for safely bringing up new services on any node. |
| **SeaweedFS** | A distributed file system designed to handle large amounts of small files. It's being planned as a future role for the `appliance` node, which would add distributed storage capacity to the cluster. |
| **Sudoers** | The configuration file (and `/etc/sudoers.d/` directory) that defines which users can run which commands as which other users. Misconfiguring it can lock out administrative access, hence the `visudo` validation step. |
| **Visudo** | A safe editor for sudoers files. It validates syntax before saving, preventing broken configurations that could lock out all sudo access. Used in the playbook with the `-cf` (check file) flag. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:22 AM EST.*
