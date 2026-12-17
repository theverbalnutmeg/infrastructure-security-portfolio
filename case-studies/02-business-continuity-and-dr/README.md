# Case Study 02: Business Continuity & Automated Disaster Recovery (BC/DR)

## Executive Summary

**Objective:** Implement automated power-loss mitigation and continuous availability monitoring to protect self-hosted infrastructure from unclean shutdowns, filesystem corruption, and silent service outages.  
**Scope:** Uninterruptible Power Supply (UPS) integration, Network UPS Tools (NUT) primary/secondary shutdown orchestration, and real-time service monitoring with mobile incident alerting.  
**Outcome:** Achieved zero-touch graceful shutdowns across distributed nodes during extended power events and sub-minute alerting for core network and application outages.

---

## Risk & Operational Drivers

In a self-hosted production environment, availability and data integrity are threatened by two recurring operational risks:

1. **Unclean Shutdowns & Data Corruption:** Sudden utility power loss risks corrupting active ZFS transactions, containerized databases, and Linux root filesystems—leading to lengthy manual recovery or permanent data loss.
2. **Manual Intervention Bottlenecks:** Power outages frequently occur unattended. Relying on manual SSH logins to shut down servers before battery depletion is not a viable continuity plan.
3. **Silent Service Degradation:** Without active synthetic monitoring, a crashed DNS resolver, stopped container, or dropped network link goes undetected until an end user experiences a hard outage.

---

## BC/DR & Monitoring Architecture

```mermaid
graph TD
    Power((Utility Power)) --> UPS[CyberPower PR1500LCDRT2U<br/>Battery Backup]
    UPS -->|USB-B Telemetry| Primary[NUT Primary - netserver<br/>Raspberry Pi 5]
    Primary -->|TCP 3493 Shutdown Signal| Secondary[NUT Secondary - netclient<br/>Raspberry Pi 3B + OLED Status]

    subgraph Availability Monitoring
        Kuma[Uptime Kuma<br/>Running on Atlas] -->|HTTP / Ping / TCP Checks| Router[Flint 2 Router]
        Kuma -->|Checks| Primary
        Kuma -->|Checks| Secondary
        Kuma -->|Checks| Apps[Core Services<br/>Navidrome, Jellyfin, Vaultwarden]
    end

    Kuma -->|Outage Trigger| Ntfy[ntfy Push Service]
    Ntfy -->|Real-Time Alert| Mobile[Mobile Incident Notification]
```

---

## Implementation & Availability Controls

| Control Domain | Implementation | Security & Program Impact |
| :--- | :--- | :--- |
| **Power Protection & Telemetry** | Connected a **CyberPower PR1500LCDRT2U** UPS via USB-B to the primary Raspberry Pi 5 running **NUT (`usbhid-ups` driver)** in `netserver` mode. | Provides continuous battery charge, load, and line-voltage telemetry to trigger automated thresholds before battery exhaustion. |
| **Automated Graceful Shutdown** | Configured **NUT `upsmon`** in a primary/secondary topology, with the Raspberry Pi 3B running as a `netclient` listening over the local LAN. | Guarantees ordered, automated shutdowns (`shutdown -h +0`) across dependent nodes when the UPS hits low-battery state, preventing filesystem corruption. |
| **Continuous Availability Monitoring** | Deployed **Uptime Kuma** on `Atlas` to run continuous heartbeat checks against the perimeter router, DNS nodes, and containerized services. | Establishes a single-pane-of-glass view of infrastructure uptime and historical availability metrics. |
| **Real-Time Incident Alerting** | Integrated Uptime Kuma with **ntfy** for instant mobile push notifications on state changes (down/up). | Reduces Mean Time to Detect (MTTD) from hours to under 60 seconds without relying on fragile SMTP email relays. |
| **Out-of-Band Local Visibility** | Restored a **1.3-inch OLED status display** on the secondary Pi node to surface live system status directly on the hardware. | Enables immediate physical triage during network outages when SSH or web dashboards are unreachable. |

---

## Key Architecture Decisions

* **Dedicated Low-Power NUT Primary:** Hosting the NUT primary server on a low-wattage Raspberry Pi 5 rather than the main `Atlas` compute server ensures UPS telemetry and shutdown signaling remain active even if the primary server is offline for maintenance.
* **Lightweight Push Alerting (`ntfy`) Over Email:** Traditional SMTP alerting frequently breaks due to credential rotation, TLS changes, or spam filtering. Using `ntfy` provides a lightweight, API-driven notification pipeline with minimal maintenance overhead.

---

## Verification & Validation

Before marking the BC/DR architecture production-ready, the following operational tests were executed:

* **Forced Shutdown Drill:** Executed a controlled NUT forced shutdown test (`upsmon -c fsd`) to verify that the secondary node (`netclient`) received the signal and powered down cleanly before the primary node initiated its own shutdown.
* **Alerting Latency Validation:** Intentionally stopped a monitored service container and confirmed Uptime Kuma detected the outage and delivered an `ntfy` mobile push alert within one polling cycle, followed by a recovery alert upon restart.
* **Post-Outage Recovery Check:** Verified that all core services (`pihole-FTL`, `unbound`, `nut-server`, `nut-monitor`, and Docker Compose stacks) automatically resumed normal operation via `systemd` and container restart policies upon power restoration.
