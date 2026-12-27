# 🧯 Incident report: Immich database failure and Docker move to XFS

| | |
|---|---|
| **Date** | 15 December 2026 |
| **System** | Unraid NAS (home lab) |
| **Severity** | Medium: Immich unavailable, no data lost |
| **Status** | ✅ Resolved. RAM test and parity verification tracked separately |
| **Author** | Damian |

---

## 📋 Summary

After an unclean shutdown, Immich's database failed in the same way as in [September](2026-09-25-disk-failure-recovery.md): `Permission denied` on its own config file. Recreating the container worked again, but only until the next failure. This time I removed the underlying risk by moving appdata, photos and Docker's storage off the NTFS disk and onto XFS.

## 🔎 What happened

| Stage | Observation |
|---|---|
| Array start | Unraid detected an unclean shutdown, ran `ntfsfix` on both NTFS disks and started a parity check |
| Parity check | It ran as a **correcting** check even though "Write corrections to parity" was unticked. Cancelled after 22 seconds, with 13 corrections written to parity |
| Containers | immich-postgres exited with code 1, taking immich-server down with it |
| After the move | immich-server still couldn't reach the database, although the database itself was healthy |

## 🎯 Root causes

1. **Docker's storage was on NTFS.** Container layers holding Linux permissions were on a filesystem that gets repaired after every unclean shutdown.
2. **A leftover Docker bridge.** An old custom network had left its Linux bridge behind, on the same subnet as the new one. Traffic between containers was being routed to the dead bridge.

## 🛠️ Fix

1. Backed up the database directory to a separate XFS disk.
2. Copied appdata and photos to an XFS disk with `rsync`, and kept the originals.
3. Moved Docker's directory to the same XFS disk and reinstalled nine containers from their saved templates.
4. Found the duplicate subnet with `ip route`, then removed the stale interface with `ip link delete`.
5. Tested each connection from inside a container (database by name, database by IP, then Redis) before starting immich-server.
6. Updated Unraid from 7.4.0 to 7.4.1.

## ✅ Verification

- All nine containers running, and all six web interfaces loading.
- On 28 December all nine containers started by themselves after a full reboot and array restart.

## 📝 Lessons learned

- **A fix that works twice is a workaround.** Recreating the container treated the symptom. Moving the storage removed the cause.
- **Test the network path, not just the service.** The database was healthy the whole time. The route to it wasn't.
- **Don't assume a tick box was honoured.** The log showed what the parity check was really doing.
