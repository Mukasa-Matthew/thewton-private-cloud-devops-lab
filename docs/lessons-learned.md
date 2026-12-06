# Lessons Learned

## Infrastructure preparation (2026-12-06)
1. **The OS release limits the cloud release.** Ubuntu 26.04 supports only OpenStack 2026.1 and newer. Check the support matrix before installing the node OS.
2. **Check channel availability before planning around a release.** `2026.1/stable` wasn't published yet, so the install has to wait for a deliberate decision.
3. **Prove the network path before depending on it.** A temporary IP plus a source-bound ping on VMnet6 rules out the VMware layer if floating IPs misbehave later.
4. **Leave interfaces and disks the platform will claim untouched.** The temporary test IP was removed, and `/dev/sdb` was inspected read-only and left raw.
5. **Size root for the platform, not the OS.** The control-plane data lands on root.
6. **Snapshot before disruptive changes.** Snapshots are for rollback, not backup, and long snapshot chains should be avoided.
7. **Capture evidence while you work.** Screenshots and raw output are much harder to reconstruct later.
