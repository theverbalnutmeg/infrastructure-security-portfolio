# ADR 001: Bare-Metal Debian + Docker Compose vs. Proxmox VE

* **Status:** Accepted
* **Scope:** Primary compute and storage node (`Atlas` — ASRock DeskMeet X600, AMD Ryzen 5 8600G, 32GB DDR5, 14TB ZFS `tank`)
* **Related Case Study:** [Case Study 03: Atlas Infrastructure Migration](../case-studies/03-atlas-infrastructure-migration/README.md)

## Context
When provisioning `Atlas` to consolidate a 1.00 TB media library and self-hosted services (Navidrome, Music Assistant, Jellyfin, Uptime Kuma, Vaultwarden), the core decision was whether to deploy a Type-1 hypervisor (**Proxmox VE**) or run **bare-metal Debian** with native ZFS and **Docker Compose**.
* **Workload Profile:** 100% of planned workloads are Linux-native containers; no Windows VMs or multi-node clustering are required.
* **Storage Integrity:** The 14TB Toshiba enterprise HDD requires native ZFS (`tank`) with straightforward snapshot, scrub, and export workflows.
* **Maintainability:** Minimizing abstraction layers on a single node reduces patch surface area and operational risk.

## Decision
Deploy **bare-metal Debian** with native OpenZFS and declarative **Docker Compose** stacks in `/srv/homelab`, rather than virtualizing the host under Proxmox VE.

## Options Considered
| Evaluation Criteria | Option A: Bare-Metal Debian + Docker *(Selected)* | Option B: Proxmox VE Hypervisor |
| :--- | :--- | :--- |
| **Operational Complexity** | **Low.** Single minimal OS layer to patch, monitor, and back up. | **Medium–High.** Requires managing hypervisor host, VM/LXC lifecycles, and virtual bridges. |
| **ZFS & Hardware Access** | **Native.** Direct host access to the 14TB ZFS pool and Ryzen 8600G iGPU. | **Complex.** Requires LXC UID/GID mapping or disk/HBA passthrough to a Docker VM. |
| **Resource Overhead** | **Minimal.** Full 32GB DDR5 RAM dynamically shared between ZFS ARC and containers. | **Moderate.** Static RAM allocation per VM reduces flexibility for ZFS caching. |
| **VM / Multi-OS Isolation** | **Limited.** Optimized for containers; full VMs require KVM/QEMU if needed later. | **High.** Native support for full VM snapshots, cloning, and isolated test OSes. |
| **Operator Familiarity** | **High.** Builds directly on 20 years of hands-on Debian/Ubuntu Linux experience. | **Moderate.** Introduces Proxmox-specific storage and clustering concepts. |

## Rationale
1. **Right-Sizing Architecture:** Proxmox excels in multi-node clusters or heavy VM environments. For a single node running containerized Linux services, a hypervisor adds complexity without proportional security or business value.
2. **Eliminating Passthrough Friction:** Running Docker directly on Debian allows containers to bind-mount ZFS datasets (`/tank/media/music`, `/tank/media/video`) natively without LXC UID mapping or virtual disk overhead.
3. **Minimal Maintenance Surface:** Debian's conservative package lifecycle and lean base install shrink the attack surface and speed up recovery during hardware moves or rebuilds.

## Consequences
### Positive
* **Faster Recovery & Portability:** Application state lives in `/srv/homelab` Compose files on the NVMe boot drive, decoupled from the 14TB `tank` ZFS pool.
* **Predictable Safe-Shutdowns:** Teardown before relocation or power events takes two deterministic steps (`docker compose down` and `zpool export tank`).
* **Maximum Hardware Efficiency:** Zero hypervisor overhead leaves full CPU, iGPU, and RAM headroom for ZFS and media workloads.

### Accepted Trade-Offs & Mitigations
* **No Built-In Web VM Snapshot UI:** Mitigated by native ZFS snapshots for data integrity and version-controlling Compose configs and scripts in a private GitHub repo.
* **Shared Kernel Across Containers:** Mitigated by isolating untrusted IoT devices on a separate subnet, avoiding inbound WAN port forwarding, and running minimal trusted images.
