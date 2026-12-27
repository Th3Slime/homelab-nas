# 🧯 Incident report: Docker down after a reboot, and 715 parity errors

| | |
|---|---|
| **Date** | 27–28 December 2026 |
| **System** | Unraid NAS (home lab) |
| **Severity** | Low: all containers offline overnight, no known data loss |
| **Status** | 🟡 Service restored. Parity verification still open |
| **Author** | Damian |

---

## 📋 Summary

After a reboot for cable management, Docker reported **"Docker Service failed to start"**. The array had come up in **Maintenance Mode**, which leaves the disks unmounted, so Docker had no storage to load from. A parity check was also running, so I let it finish before restarting the array normally. It corrected 715 sync errors.

## 🕒 Timeline

| When | Event |
|---|---|
| 27 Dec, 22:41 | Parity check starts, with the array in Maintenance Mode |
| 27 Dec, 22:43 | Docker found to be down. Decision: let the check finish, since cables had just been moved |
| 28 Dec, 01:24 | Check completes in 2 h 43 min: **715 errors corrected**, 0 disk errors |
| 28 Dec, 04:25 | Kernel log and SMART checked on all seven disks: clean |
| 28 Dec, ~04:30 | Array restarted in normal mode. All nine containers start by themselves |

## 🧪 Diagnosing the parity errors

| Check | Result | What it tells me |
|---|---|---|
| Reallocated, pending and uncorrectable sectors | 0 on all 7 disks | No sign of failing media |
| UDMA CRC errors | 0 on all 7 disks | No sign of a bad SATA cable |
| Kernel log for ATA and I/O errors | None since boot | No link resets or read failures |
| Parity history | 771 errors on 1 October, found but **not corrected** | Most of the 715 are probably that same backlog |

The backlog is the likeliest explanation, but it isn't proven. The original 771 errors were found before the RAM upgrade, so the new RAM didn't cause those. It still hasn't been tested, so I can't rule it out for anything since.

## 📌 Follow-up actions

| Priority | Action | Status |
|---|---|---|
| 🔴 High | Run Memtest86+ overnight on the 20 GB of mixed RAM (target: 0 errors) | ⏳ Open |
| 🔴 High | Then run a **non-correcting** parity check (target: 0 errors) | ⏳ Open |
| 🔴 High | Hold off on uploading the photo library until both pass | ⏳ Open |
| 🟠 Medium | Reserve a fixed address for the NAS on the router, since its address changed after the reboot | ⏳ Open |

## 📝 Lessons learned

- **Check the array mode before blaming Docker.** "Failed to start" was a storage problem, not a Docker one.
- **"Parity is valid" doesn't mean parity is correct.** It only means no disk is disabled. A check that finds 0 errors is the real proof.
- **Correct, then verify.** One correcting pass fixes the mismatches. A second, read-only pass shows whether they stay fixed.
