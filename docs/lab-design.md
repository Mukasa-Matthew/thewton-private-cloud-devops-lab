# Lab Design

## Goals
1. A realistic single-node private cloud on existing hardware.
2. Isolation between management and cloud traffic, and between OS and cloud storage.
3. Fast, reliable rollback at every risky step.
4. Every step documented with its reasoning and evidence.

## Compute
| Item | Value | Reason |
|---|---|---|
| vCPU | 12 | Control plane plus nested instances are CPU-heavy |
| RAM | ~23 GiB | Largest allocation the host can reasonably spare |
| Swap | 8 GiB | Buffer against memory spikes during bootstrap |
| Nested virtualization | Intel VT-x exposed to guest | Nova needs hardware acceleration for instances inside the VM |

## Storage
| Disk | Size | Layout | Purpose | Status |
|---|---|---|---|---|
| `/dev/sda` | 160 GiB | Boot partition + LVM; root LV `/dev/ubuntu-vg/ubuntu-lv` 150 GiB (~148 GiB FS, ~129 GiB free) | OS, snaps, control-plane data | ✅ |
| `/dev/sdb` | 100 GiB | None: no partition table, no filesystem signatures | OpenStack storage | ✅ attached · 📋 not consumed |

**Why a dedicated disk:** OpenStack storage growth or a storage rebuild can't fill or damage the OS disk. Storage backends such as MicroCeph also claim whole raw disks.

**Why root was expanded (120 → 150 GiB):** Sunbeam's control plane (snaps, Kubernetes, container images, databases) lives on the root filesystem.

> `/dev/sdb` has **not** been configured for MicroCeph or consumed by OpenStack. Its final use follows Sunbeam 2026.1's storage requirements.

## Rollback
- VMware snapshot **`Pre-OpenStack-Installation`** taken after preparation ✅
- Planned: a post-bootstrap snapshot once OpenStack is healthy 📋
