# Network Design

## Networks
| | Management | External / provider |
|---|---|---|
| VMware network | VMnet8 (NAT) | VMnet6 (host-only) |
| Subnet | `192.168.82.0/24` | `10.10.10.0/24` |
| Gateway | `192.168.82.2` (VMware NAT) | `10.10.10.1` (host adapter) |
| VMware DHCP | ⚠️ not recorded for the guest | Disabled |
| VMware NAT | Yes | Disabled |
| Guest interface | `ens33` | `ens34` |
| Guest address | `192.168.82.147/24` | None (interface UP, unconfigured) |
| Purpose | SSH, updates, snaps, internet | OpenStack external network, future floating IPs |

## Rationale
- **VMnet8 NAT for management:** outbound internet without exposing the node on the physical LAN.
- **Separate VMnet6 for provider traffic:** keeps OpenStack's external network isolated from management. Floating IPs stay directly reachable from the host at `10.10.10.1`.
- **DHCP and NAT disabled on VMnet6:** OpenStack networking (OVN) must own address allocation. A VMware DHCP server would hand out conflicting addresses.
- **No IP on `ens34`:** the interface is left unconfigured for OpenStack to take over. ⚠️ Confirm against Sunbeam 2026.1 docs.

## Verification ✅
A temporary `10.10.10.2/24` was added to `ens34`, then:
```bash
ping -c 4 -I 10.10.10.2 10.10.10.1
```
Result: 4 transmitted, 4 received, 0% loss, average ≈0.331 ms. The temporary address was then removed. `ens34` currently has **no** IPv4 address.

## Open items
- 📋 Confirm whether `ens33` is DHCP-assigned. If so, make `192.168.82.147` static or reserved before bootstrap.
- 📋 Define the OpenStack external network allocation pool inside `10.10.10.0/24`, excluding `10.10.10.1`.
