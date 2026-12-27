# 🖥️ Homelab NAS — Repurposed Desktop → Self-Hosted Server

Turning a spare desktop into a dedicated network-attached storage (NAS) and self-hosting platform running Unraid — built as a hands-on lab for storage, containers, networking, and cybersecurity.

## 📌 Overview

I took an ageing desktop PC that was sitting unused and rebuilt it into a dedicated home server. Rather than buying an off-the-shelf NAS, I went the DIY route to learn the underlying infrastructure — storage architecture, Linux administration, containerisation, networking, and security — from the ground up.

The result is a low-cost, self-hosted server designed to replace paid cloud subscriptions, which doubles as a practical lab environment for IT and cybersecurity skill-building.

**Status (28 December 2026):** live. ✅ 7 drives active (1 parity + 6 data) with clean SMART results. ✅ Nine containers running, and they start by themselves after a reboot. 🟡 The last parity check corrected 715 errors, so a RAM test and a clean verification check come before the photo library goes on. ⚪ The Disk 2 slot is still empty, with a spare drive ready. Recoveries are written up in [Incidents](#-incidents).

## 🎯 Why I built it

- **Own my data** — self-hosted photo backup and file sync instead of monthly cloud fees.
- **Learn by doing** — a real, always-on system is the best way to build practical infrastructure and security skills that don't come from tutorials alone.
- **Resourcefulness** — reuse old hardware and salvaged drives instead of buying new.

## 🧰 Hardware

| Component | Detail |
|---|---|
| Case | BitFenix mid-tower (repurposed) |
| Motherboard | Gigabyte GA-B85-HD3-A (LGA1150, Intel B85) |
| CPU | Intel Core i5-4460 (4C/4T, Haswell) — HD 4600 iGPU w/ QuickSync |
| RAM | 20 GB DDR3, mixed sticks (upgraded from 8 GB, memory test pending; 32 GB matched kit planned) |
| Storage controller | ASM1166 6-port PCIe SATA card (non-RAID / AHCI HBA) |
| Drives | 7 × 1 TB 2.5" SATA HDD active — 1 parity + 6 data. Disk 2 slot empty after a drive failure, two spares fitted but unassigned (expandable — 6 onboard + 6 card ports) |
| Boot | USB flash drive (Unraid boots from USB by design) |
| Cache | 2.5" SATA SSD for app/container data (planned) |
| PSU | 525 W |
| Licence | Unraid OS Unleashed — unlimited attached devices |

**Design note:** the motherboard's 6 SATA ports were a hard limit, so I added a PCIe HBA to scale drive count — a deliberate choice of a plain AHCI controller over a hardware-RAID card, since Unraid manages redundancy itself. The licence tier was the second ceiling: the entry tier caps attached devices, so expanding past six meant moving up to Unleashed. Two limits, two different kinds of fix.

## 🗄️ Storage architecture

- **Array:** 7 active drives — 1 dedicated parity disk + 6 data disks, ~6 TB usable. The Disk 2 slot is empty after a controller/firmware failure; parity was resynced without it. Parity is designed to rebuild any single failed drive, and it's being re-verified after [715 errors were corrected in December](docs/incidents/2026-12-28-maintenance-mode-and-parity.md).
- **Expanded live:** the array grew from 4 drives to 8 while in service. Each expansion meant stopping the array, assigning the new disk, and letting parity rebuild — routine on paper, and a genuinely useful thing to have done under real conditions.
- **Cache pool (planned):** SSD tier for Docker app data and active writes, keeping the spinning disks quiet and apps responsive. Container data living on the array is the main performance bottleneck.
- **Filesystem migration (part done):** two disks carried over as NTFS from a previous life. Docker storage, appdata and photos [moved off NTFS onto XFS in December](docs/incidents/2026-12-15-docker-moved-to-xfs.md), after unclean shutdowns broke Immich's database twice. Converting the two NTFS disks themselves is the remaining step.
- **Dual parity (planned):** a second parity disk, now that the licence allows unlimited devices.

```
┌──────────────────────────────┐
│ UNRAID OS │ ← boots from USB
├──────────────┬───────────────┤
│ ARRAY │ CACHE (SSD) │
│ 1 parity + │ Docker / │
│ 6 data │ app data │
│ ~6 TB usable │ (planned) │
└──────┬───────┴───────┬────────┘
onboard SATA ×6 ASM1166 PCIe HBA ×6
```

## 📦 Services (self-hosted stack)

Deployed as Docker containers via Unraid's Community Applications:

| Service | Purpose | Replaces | Status |
|---|---|---|---|
| Pi-hole | Ad & tracker blocking (DNS), with Quad9 upstream and DNSSEC | — | ✅ Live, rolling out to devices |
| Immich | Photo & video backup with AI search | Google Photos / iCloud | ✅ Live, photo upload pending |
| Jellyfin | Media streaming (hardware transcoding via QuickSync) | Plex / streaming subs | ⚙️ Running, libraries to add |
| Tailscale | Secure remote access (zero-trust VPN) | Exposed ports | ⏸️ To be reinstalled |
| Nginx Proxy Manager | Reverse proxy + TLS for internal services | — | ✅ Live |
| Grafana | Metrics dashboards for system and services | — | ⚙️ Running, needs Prometheus back |
| Prometheus | Metrics collection feeding Grafana | — | ⏸️ To be reinstalled |
| Uptime Kuma | Uptime monitoring and alerting | — | ⚙️ Running, monitors to add |
| Vaultwarden | Self-hosted password manager | 1Password / paid Bitwarden | ⏳ Planned |
| Nextcloud | File sync, calendar, contacts | Dropbox / Google Drive | ⏳ Planned |
| Home Assistant | Home automation | — | ⏳ Planned |

## 💰 Cost impact

Immich is deployed to take over from paid cloud photo storage, using hardware I already own. The photo library hasn't moved across yet: the RAM and parity checks have to pass first, and the cloud copy stays until the NAS copy is verified and backed up.

## 🧠 Skills demonstrated

- **Linux server administration** — Unraid (Slackware-based), CLI, services, boot process
- **Storage & data protection** — parity/redundancy concepts, live array expansion, degraded-array recovery, SMART monitoring
- **Hardware & troubleshooting** — PCIe/SATA expansion, controller selection, drive diagnostics, power/thermal planning
- **Containerisation** — Docker deployment and management across a nine-container stack, volume and persistent-data management, log-driven debugging
- **Container networking** — bridge vs macvlan networking modes and when each is appropriate; diagnosing port conflicts and IP allocation
- **Networking** — DHCP, DNS, static reservations, reverse proxy + TLS termination, mesh VPN, VLAN segmentation (planned)
- **Monitoring & observability** — metrics dashboards and uptime alerting across the stack
- **Security mindset** — least-exposure design, VPN-based remote access instead of port forwarding, credential hygiene, notifications & monitoring
- **Documentation** — repeatable build notes and a maintained roadmap

## 🔧 Troubleshooting log

Real problems hit and solved. This is the part of the project I've learned the most from.

**Pi-hole wouldn't resolve DNS on the default bridge network.** Port 53 was already bound on the host. The fix was moving Pi-hole to a macvlan network, giving the container its own MAC address and IP directly on the LAN rather than sharing the host's network stack. Understanding why bridge and macvlan behave differently — and that a DNS server binding a privileged port is exactly the case where macvlan earns its keep — was the single most useful thing I learned in this project.

**Immich wouldn't accept logins on first deployment.** Worked the problem through container logs and service dependencies rather than tearing the stack down and reinstalling. Resolved once dependent services had fully initialised — a lesson in container start-up ordering, and in reading logs before reaching for a rebuild.

**The GUI wasn't enough.** Several faults were only diagnosable from the command line, where the web interface gave incomplete or misleading output. Dropping to the shell to inspect container state, network interfaces, and logs directly became routine rather than a last resort.

**A data disk dropped out of the array.** Because the array is parity-protected, the disk's contents remained readable as an emulated device while the physical drive was diagnosed. Working through it reinforced the practical difference between redundancy and backup — parity buys you time and a rebuild path, it doesn't replace a copy of your data elsewhere.

**Immich's database wouldn't start after an unclean shutdown.** Postgres failed with `Permission denied` on its config file. The error path pointed inside the container rather than at the data directory, so I backed up the database first and then traced the fault to the container's writable layer on an NTFS disk. Recreating the container from its template fixed it, and neither the image nor the database needed repairing. [Full write-up →](docs/incidents/2026-09-25-disk-failure-recovery.md)

**Containers couldn't reach a healthy database.** After Docker's storage moved to a new disk, immich-server failed even though Postgres was fine. `ip route` showed two bridges on the same subnet: an old Docker network had left its interface behind and was swallowing the traffic. Removing the stale bridge fixed it. [Full write-up →](docs/incidents/2026-12-15-docker-moved-to-xfs.md)

**Docker failed to start after a reboot.** The array was in Maintenance Mode, so no disks were mounted. Restarting the array normally brought all nine containers back. [Full write-up →](docs/incidents/2026-12-28-maintenance-mode-and-parity.md)

**Pi-hole looked dead from the NAS itself.** `nslookup` returned "host unreachable" on the server but worked from a PC. By default, a macvlan container and its own host can't talk to each other, so DNS tests have to come from another device, and the NAS shouldn't use its own Pi-hole for DNS.

**Locked out of Immich.** Listing the accounts with `immich-admin` showed the login email had been saved with a typo. Check the username before assuming the password is wrong.

## 🚨 Incidents

Formal write-ups of outages and recoveries, covering timeline, diagnosis, root cause, fix and follow-up actions.

| Date | Incident | Impact | Status |
|---|---|---|---|
| 2026-12-28 | [Docker down after a reboot, and 715 parity errors](docs/incidents/2026-12-28-maintenance-mode-and-parity.md) | All containers offline overnight. No known data loss | 🟡 Service restored. Parity verification open |
| 2026-12-15 | [Immich database failure and Docker move to XFS](docs/incidents/2026-12-15-docker-moved-to-xfs.md) | Immich unavailable. No data lost | ✅ Resolved |
| 2026-09-25 | [Disk 2 failure and Immich database recovery](docs/incidents/2026-09-25-disk-failure-recovery.md) | Immich unavailable. No data lost | ✅ Resolved. Disk 2 replacement pending |

## 🔧 Builds

| Build | What it is | Status |
|---|---|---|
| [Network switch inside the case](docs/builds/network-switch-mount.md) | Managed switch mounted in a spare 5.25" bay, with the fit checked in a 3D model first | 🟡 Designed, not installed |

## 🗺️ Roadmap

**Done**

- [x] Unraid install & first boot (USB)
- [x] PCIe SATA HBA installed and detected
- [x] Initial array with parity protection
- [x] Healthy SMART status across all drives
- [x] Array expanded from 4 to 8 drives with parity rebuild
- [x] Upgraded to Unraid Unleashed licence (unlimited devices)
- [x] Pi-hole deployed — network-wide DNS ad blocking
- [x] Immich deployed
- [x] Jellyfin deployed with QuickSync hardware transcoding
- [x] Nginx Proxy Manager deployed — reverse proxy + TLS
- [x] Grafana deployed
- [x] Uptime Kuma deployed
- [x] Diagnose and remove failed Disk 2
- [x] Recover Immich database after unclean shutdown
- [x] RAM upgraded from 8 GB to 20 GB
- [x] Docker storage, appdata and photos moved from NTFS to XFS
- [x] Upgraded to Unraid 7.4.1
- [x] Pi-hole switched to Quad9 with DNSSEC, blocking tested from a client
- [x] All containers confirmed to start by themselves after a reboot

**Next up, in order**

- [ ] Memtest86+ overnight on the new RAM
- [ ] Non-correcting parity check with 0 errors
- [ ] Off-server backup of photos and appdata
- [ ] Upload the photo library to Immich, sorted by person, device, year and month
- [ ] Fixed address for the NAS on the router

**Planned**

- [ ] Scheduled Immich database backup script — high priority
- [ ] Convert Disks 1 and 3 from NTFS to XFS
- [ ] SSD cache pool for containers
- [ ] Assign a spare 1 TB drive as the new Disk 2
- [ ] Install the managed switch in the case
- [ ] Add a 4 TB drive — Unraid parity must be at least as large as the biggest data disk, so the 4 TB drive goes in as the new parity disk first, with the old 1 TB parity reused as a data disk
- [ ] SMART monitoring script, including load-cycle count tracking
- [ ] RAM upgrade 20 GB → 32 GB matched kit
- [ ] Second parity disk for dual-parity redundancy
- [ ] Roll out Pi-hole as DNS across every device on the network
- [ ] Reinstall Tailscale, then use it for remote Immich access
- [ ] Reinstall Prometheus and connect it to Grafana
- [ ] Deploy Vaultwarden and Nextcloud
- [ ] Home Assistant for home automation
- [ ] UPS for clean shutdown on power loss
- [ ] VLAN network segmentation
- [ ] Security lab: isolated VMs (Kali + intentionally vulnerable targets) for hands-on pentesting practice

**Ideas to explore**

- [ ] **Scrutiny** — SMART history and alerts for every drive in one dashboard
- [ ] **ntfy** — phone notifications for failed containers, parity results and disk warnings
- [ ] **Unbound** — a self-hosted recursive DNS resolver behind Pi-hole
- [ ] **Second Pi-hole** on separate hardware, so DNS survives a NAS reboot
- [ ] **Wazuh or Splunk** — home SIEM fed by Pi-hole and proxy logs
- [ ] **Active Directory lab** — domain controller and Windows clients (after 32 GB RAM and an SSD cache)
- [ ] **OPNsense** — firewall and routing between VLANs
- [ ] **Paperless-ngx** — searchable document archive

## 📝 Lessons learned

- **Match the controller to the job** — a plain AHCI HBA beats a hardware-RAID card when the OS handles redundancy.
- **Plan around the platform's limits** — SATA port count, RAM ceiling, and licensing device caps all shaped the design.
- **Drive choice matters more than drive count** — the 2.5" drives in this build are SMR, which rewrite entire shingled zones on every write. They're cheap and plentiful, but they make parity rebuilds slow and raise the odds of a drive timing out mid-rebuild. Future expansion will use CMR.
- **Redundancy is not backup** — parity survives a disk failure. It doesn't survive a mistake, a fire, or a delete. Knowing the difference is the point.
- **"Parity is valid" isn't proof** — it only means no disk is disabled. A check that finds 0 errors is the proof.
- **Security first, exposure last** — remote access belongs behind a VPN, never a forwarded port.
- **The GUI is a convenience, not the source of truth** — every hard problem in this build was solved on the command line.
- **Keep container storage on a Linux-native filesystem** — NTFS under Linux handles unclean shutdowns badly, and one crash became a database outage.
- **Read the error, back up, then act** — the error path pointed straight at the real fault, and a backup before any change makes every next step reversible.
- **Cheap ≠ limited for learning** — old hardware is a fantastic, low-risk platform to break things and understand why they break.

## 🔒 Note

This repository documents a personal home lab. Hostnames, internal IP addresses and subnets, drive serial numbers, custom or identifying names (such as user-created shares and Docker networks), licence identifiers, credentials, keys, and configuration files have all been intentionally omitted. Standard Unraid and Immich default paths (such as `appdata` and `system`) are kept, since they're the same on every install and help explain the troubleshooting. Nothing here should be treated as production configuration.

The reasoning is the transferable part — anyone reproducing this build needs the decisions, not my specific values.

---

Built and documented as an ongoing learning project. Feedback and homelab war stories welcome — open an issue or reach out.
