# Infrastructure & Security Architecture Portfolio

Hands-on architecture documentation, Architecture Decision Records (ADRs), and project post-mortems demonstrating network segmentation, zero-trust remote access, automated business continuity/disaster recovery (BC/DR), and phased infrastructure migration.

Built and maintained as a production-grade home infrastructure environment to apply **IT Project Management**, **Technical Program Management (TPM)**, and **Cybersecurity Implementation** best practices.

---

## High-Level Network & Systems Topology

```mermaid
graph TD
    ISP[AT&T Fiber Gateway<br/>IP Passthrough] --> Router[GL.iNet Flint 2 Router<br/>Firewall & DHCP]
    Router --> Switch[TL-SG108E Managed Switch]

    subgraph Segmented Networks
        Switch --> LAN[Primary LAN / 5GHz]
        Switch --> IoT[Isolated IoT Subnet]
    end

    subgraph Redundant DNS & Security
        LAN --> DNS1[Pi-hole v6 + Unbound<br/>Raspberry Pi 5 - Primary]
        LAN --> DNS2[Pi-hole v6 + Unbound<br/>Raspberry Pi 3B - Secondary]
    end

    subgraph Compute & Storage
        LAN --> Atlas[Atlas Server<br/>Ubuntu 26.04.1 LTS / Docker / 14TB ZFS]
    end

    subgraph Remote Access & BC/DR
        Tailscale[Tailscale Mesh VPN<br/>Zero-Trust Remote Access] -.-> Atlas
        UPS[CyberPower PR1500LCDRT2U<br/>NUT Primary/Secondary] --> DNS1
        UPS --> DNS2
        Kuma[Uptime Kuma + ntfy<br/>Availability Alerting] -.-> Atlas
    end
```

---

## Portfolio Index

| Project | Domain | Key Technologies | PM & Security Focus |
| :--- | :--- | :--- | :--- |
| **[01: Network Segmentation & Zero-Trust DNS](case-studies/01-network-segmentation-and-dns/)** | Network Security | GL.iNet Flint 2, TL-SG108E, Pi-hole v6, Unbound, Tailscale | Blast-radius containment, IoT isolation, recursive DNS privacy |
| **[02: Business Continuity & Automated DR](case-studies/02-business-continuity-and-dr/)** | Availability / BC-DR | CyberPower UPS, NUT, Uptime Kuma, ntfy | Automated graceful shutdown, availability monitoring, incident alerting |
| **[03: Atlas Infrastructure Migration](case-studies/03-atlas-infrastructure-migration/)** | Infrastructure Delivery | Ubuntu 26.04.1 LTS, ZFS, Docker Compose, rsync | Phased 1 TB data migration, checksum verification, capacity planning |

---

## Architecture Decision Records (ADRs)

* **[ADR 001: Bare-Metal Ubuntu + Docker vs. Proxmox](adrs/001-bare-metal-ubuntu-vs-proxmox.md)** *(In Progress)*
* **[ADR 002: Tailscale Mesh VPN vs. Perimeter Port Forwarding](adrs/002-tailscale-zero-trust-vs-port-forwarding.md)** *(In Progress)*
