# Case Study 03: Atlas Infrastructure Migration & 1 TB ZFS Deployment

## Executive Summary

**Objective:** Consolidate aging, siloed network storage and media services onto a single, high-integrity compute and storage node (`Atlas`) capable of supporting containerized applications and a ~300,000-track (1.00 TB) digital media library.  
**Scope:** Custom hardware provisioning, bare-metal Linux and ZFS storage deployment, phased data migration from a legacy Buffalo TeraStation NAS, and containerized service cutover.  
**Outcome:** Completed a zero-data-loss 1.00 TB migration onto a 14TB ZFS storage pool (`tank`), standardized application delivery under Docker Compose (`/srv/homelab`), and established repeatable safe-shutdown procedures for hardware maintenance and relocation.

---

## Risk & Operational Drivers

Consolidating legacy storage and self-hosted workloads onto a new primary server introduced four operational and delivery risks:

1. **Silent Data Corruption (Bit Rot):** Legacy consumer NAS filesystems lack end-to-end block checksums, leaving a 1.00 TB media archive vulnerable to undetected silent corruption over time.
2. **Migration Integrity & Cutover Risk:** Moving ~300,000 individual audio files over a local network carries high risk of partial transfers, permission drift, or interrupted sessions if executed manually.
3. **Operational Overhead vs. Capability:** Deploying a full Type-1 hypervisor (Proxmox) for a single-node homelab risked adding unnecessary virtualization overhead, ZFS passthrough complexity, and maintenance burden.
4. **Physical Relocation & Unclean Exports:** Relocating active ZFS storage and containerized databases without a documented teardown sequence risks pool corruption or broken container states.

---

## Migration & Storage Architecture

```mermaid
graph LR
    subgraph Legacy Infrastructure
        NAS[Buffalo TeraStation NAS<br/>1.00 TB Audio Archive]
    end

    NAS -->|Phased rsync Migration<br/>Incremental & Verified| Pool

    subgraph Atlas Server - Bare-Metal Ubuntu 26.04.1 LTS
        Boot[NVMe Boot Drive<br/>OS & Docker Configs /srv/homelab]
        Pool[14TB ZFS Pool: tank<br/>Toshiba MG07ACA14TE]

        subgraph ZFS Datasets
            Pool --> Music[/tank/media/music]
            Pool --> Video[/tank/media/video]
            Pool --> Photos[/tank/photos]
            Pool --> Files[/tank/files]
        end

        subgraph Docker Compose Stack
            Boot --> Navidrome[Navidrome & Music Assistant]
            Boot --> Jellyfin[Jellyfin Media Server]
            Boot --> Ops[Uptime Kuma & Vaultwarden]
        end

        Music --> Navidrome
        Video --> Jellyfin
    end
```

---

## Implementation & Delivery Milestones

| Project Phase | Implementation | PM & Engineering Impact |
| :--- | :--- | :--- |
| **Hardware Provisioning** | Assembled `Atlas` on an **ASRock DeskMeet X600** platform (**AMD Ryzen 5 8600G**, **32GB DDR5 RAM**, **Thermalright AXP90-X47 Full Copper** cooler, NVMe boot drive, and a **14TB Toshiba MG07ACA14TE** enterprise HDD). | Delivered a compact, power-efficient compute node with ample RAM headroom for ZFS caching and concurrent Docker workloads. |
| **Storage Architecture (ZFS)** | Initialized a 14TB **ZFS pool (`tank`)** on bare-metal **Ubuntu 26.04.1 LTS**, structured into discrete datasets (`media/music`, `media/video`, `photos`, `files`) for granular snapshot and quota management. | Introduced native copy-on-write integrity, scheduled scrubs, and clean separation between OS/container configs (NVMe) and bulk data (ZFS). |
| **Phased Data Migration** | Executed an incremental **1.00 TB `rsync` migration** from the legacy Buffalo TeraStation NAS into `/tank/media/music`, preserving timestamps, directory hierarchy, and permissions. | Eliminated cutover risk by allowing resumable, idempotent sync passes before decommissioning the legacy NAS as the primary source. |
| **Service Containerization** | Standardized all core applications (**Navidrome**, **Music Assistant**, **Jellyfin**, **Uptime Kuma**, **Vaultwarden**) under declarative **Docker Compose** stacks in `/srv/homelab`. | Enabled rapid recovery, version-controlled configuration, and clean dependency isolation without hypervisor overhead. |
| **Relocation & Teardown SOP** | Documented and scripted a two-stage safe-shutdown sequence (`docker compose down` followed by `zpool export tank`) prior to physical office relocation. | Prevented unclean ZFS imports and database lockups during planned hardware moves. |

---

## Key Architecture Decisions

* **Bare-Metal Ubuntu + Docker Over Proxmox:** Selected bare-metal Ubuntu 26.04.1 LTS with native ZFS and Docker Compose rather than a Proxmox hypervisor to minimize memory overhead, simplify direct disk access, and align with long-term operational maintainability *(detailed in [ADR 001](../../adrs/001-bare-metal-ubuntu-vs-proxmox.md))*.
* **Separation of Compute and Storage Layers:** Keeping the OS and Docker Compose definitions on the NVMe boot drive while mounting ZFS datasets as read/write volumes ensures the OS can be rebuilt or upgraded without touching the 14TB `tank` data pool.

---

## Verification & Validation

Before closing the migration and promoting `Atlas` to primary production status, the following validation checks were completed:

* **Migration Completeness Audit:** Re-ran `rsync` in dry-run/delta mode post-transfer to confirm zero remaining file deltas between the Buffalo NAS and `/tank/media/music`, then verified full library ingestion in Navidrome and Music Assistant.
* **ZFS Pool Health & Scrub Verification:** Executed `zpool status tank` and dataset capacity audits to confirm zero read, write, or checksum errors following the 1.00 TB write load.
* **Relocation Dry-Run & Recovery:** Executed the full safe-shutdown sequence (`docker compose down` + `zpool export tank`), physically relocated `Atlas` to its target office rack, and verified clean `tank` import and automatic container startup on power-on.
