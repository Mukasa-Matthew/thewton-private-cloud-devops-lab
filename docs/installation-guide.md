# Installation Guide

This guide records what has been done (✅) and what is planned (📋). **Planned commands have not been executed.**

## Phase 1: Host & VM preparation ✅
1. VMware Workstation 26.0.0 on the Dell Precision 7540 (Ubuntu Desktop host).
2. VM `THEWTON DATACENTRE` created: Ubuntu 26.04.1 LTS, hostname `thewton`, 12 vCPU, ~23 GiB RAM, 8 GiB swap.
3. VM setting **Virtualize Intel VT-x/EPT** enabled. Inside the guest, VT-x is visible.
4. Disk 1 `/dev/sda` 160 GiB with Ubuntu LVM. Root LV expanded online from 120 to 150 GiB.
5. Disk 2 `/dev/sdb` 100 GiB added and inspected read-only (no partition table or signatures). Left raw.
6. NIC 1 on VMnet8 NAT (`ens33`, `192.168.82.147/24`). NIC 2 on VMnet6 host-only (`ens34`, no IP). VMnet6 is `10.10.10.0/24`, host `10.10.10.1`, with DHCP and NAT off.
7. VMnet6 connectivity verified with a temporary address, then the address was removed. See [network-design.md](network-design.md).
8. Snapshot **`Pre-OpenStack-Installation`** taken.

## Phase 2: Release selection 🔄
Target: Canonical OpenStack **2026.1** via Sunbeam.

**Why 2026.1:** Canonical's support matrix lists Ubuntu 26.04 LTS as supported for OpenStack 2026.1 LTS, 2027.1 and 2028.1 LTS only, not 2024.1 or 2025.1. Running a release that isn't built for the node's Ubuntu base risks unsupported packages and a failed bootstrap.
Source: <https://canonical.com/openstack/docs/latest/reference/release-cycle-and-supported-versions/>

Snap Store on 6 Dec 2026: `2026.1/beta` ✅, `2026.1/edge` ✅, `2026.1/stable` ❌ not published.

**No channel has been selected or installed.** Before proceeding, re-check the official 2026.1 documentation for the recommended channel.

## Phase 3: Install & bootstrap 📋 (NOT EXECUTED)
Run inside the VM (`thewton`), from the home directory. Verify every command against the 2026.1 docs first. This form follows earlier Sunbeam single-node documentation.
```bash
snap info openstack                                                     # confirm channels
sudo snap install openstack --channel <VERIFIED_CHANNEL>                # install
sunbeam prepare-node-script --bootstrap | bash -x && newgrp snap_daemon # prepare node
sunbeam cluster bootstrap --role control,compute,storage                # bootstrap
```
Pre-flight:
- [ ] Management IP on `ens33` is static or reserved
- [ ] `ens34` still has no IP
- [ ] `/dev/sdb` still raw
- [ ] Snapshot `Pre-OpenStack-Installation` present

Post-bootstrap (📋): verify cluster health, configure the external network on `10.10.10.0/24`, launch a test instance, then take a new snapshot.
