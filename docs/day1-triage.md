# Day 6: Disk & Inode Triage

## Commands Run
- df -h /
- df -i /

## Root Filesystem (/) Snapshot
- **Free Space (Avail):** 1.5G (86% used of 11G total)
- **Inode Usage (IUse%):** 28% used (506,381 inodes free)

## Observation & Risk
- **Block space is tight (86% used):** Only 1.5G remaining on /. Risk of hitting 100% during routine OS updates or package installs.
- **Inodes are healthy (28% used):** Plenty of file slots remain; capacity pressure is purely from disk space, not inode exhaustion.

## Quick Takeaway
Checking both df -h and df -i rules out the two ways a Linux filesystem fills up: running out of raw storage blocks vs. running out of inodes.
