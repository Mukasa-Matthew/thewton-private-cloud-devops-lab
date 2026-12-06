# Evidence Index

Status: ✅ captured · ⏳ pending capture

Store captured files under `evidence/YYYY-MM-DD/` and link them here. Before committing, redact usernames, tokens, keys, passwords and anything else that would expose access to the environment.

## 2026-12-06: Infrastructure preparation
| # | Evidence | What it proves | Status | File |
|---|---|---|---|---|
| E-01 | VMware VM settings (`THEWTON DATACENTRE`: CPU, memory, VT-x, disks, NICs) | VM spec and nested virtualization setting | ⏳ pending | — |
| E-02 | `nproc`, `free -h` and `lscpu \| grep -i virtualization` output | 12 vCPU, ~23 GiB RAM, 8 GiB swap, VT-x in guest | ⏳ pending | — |
| E-03 | `lsblk` output | `sda` 160 GiB with LVM, `sdb` 100 GiB raw | ⏳ pending | — |
| E-04 | `sudo lvs` and `df -h /` output | Root LV 150 GiB, ~148 GiB filesystem | ⏳ pending | — |
| E-05 | `ip -br addr` and `ip route` output | `ens33` addressing, `ens34` UP with no IP | ⏳ pending | — |
| E-06 | VMnet6 ping output | 4/4, 0% loss, avg ≈0.331 ms | ⏳ pending | — |
| E-07 | VMware Snapshot Manager | `Pre-OpenStack-Installation` exists | ⏳ pending | — |
| E-08 | `snap info openstack` output | Channel availability on 6 Dec | ⏳ pending | — |
| E-09 | VMware Virtual Network Editor (VMnet6) | Host-only, `10.10.10.0/24`, DHCP and NAT off | ⏳ pending | — |
