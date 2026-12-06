# Engineering Log

Newest entry first.

---

## 2026-12-06: Infrastructure preparation

**Outcome:** the VM is ready for OpenStack. OpenStack is **not** installed.

### Completed ✅
- VM `THEWTON DATACENTRE` (`thewton`): Ubuntu 26.04.1 LTS, kernel 7.0.0-44-generic, 12 vCPU, ~23 GiB RAM, 8 GiB swap
- Nested virtualization enabled, with Intel VT-x exposed to the guest
- `ens33` on VMnet8 NAT: `192.168.82.147/24`, gw `192.168.82.2`
- `ens34` on VMnet6 host-only: `10.10.10.0/24`, host `10.10.10.1`, DHCP and NAT off
- VMnet6 test: `ping -c 4 -I 10.10.10.2 10.10.10.1` returned 4/4 with 0% loss and an average of ≈0.331 ms. The temporary IP was removed.
- Root LV expanded from 120 to 150 GiB (≈148 GiB filesystem, ≈129 GiB free)
- `/dev/sdb` 100 GiB attached. A read-only check found no signatures, so it was left raw.
- Snapshot `Pre-OpenStack-Installation` taken

### In progress 🔄
- Channel selection: only `2026.1/beta` and `2026.1/edge` are published

### Not done
- Sunbeam/OpenStack install, node preparation, bootstrap, instances, storage configuration

### Next
Resolve the release channel, then install, prepare the node and bootstrap.
