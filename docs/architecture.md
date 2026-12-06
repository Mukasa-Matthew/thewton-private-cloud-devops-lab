# Architecture

Status legend: ✅ implemented · 🔄 in progress · 📋 planned · ⚠️ not yet verified

## Layers
| Layer | Component | Status |
|---|---|---|
| Physical | Dell Precision 7540, Intel Core i7-9750H (6C/12T), Ubuntu Desktop, host storage incl. `/mnt/storage` (~273 GB available when checked) | ✅ |
| Hypervisor | VMware Workstation 26.0.0 | ✅ |
| Virtual networks | VMnet8 (NAT), VMnet6 (host-only, `10.10.10.0/24`) | ✅ |
| Node VM | `THEWTON DATACENTRE` / `thewton`: Ubuntu 26.04.1 LTS, kernel 7.0.0-44-generic, 12 vCPU, ~23 GiB RAM, 8 GiB swap, nested VT-x | ✅ |
| Node storage | `/dev/sda` 160 GiB (LVM root 150 GiB) · `/dev/sdb` 100 GiB raw | ✅ |
| Cloud platform | Canonical OpenStack 2026.1 via Sunbeam, single node (control + compute + storage) | 📋 |
| Workloads | OpenStack instances, floating IPs on `10.10.10.0/24` | 📋 |
| Automation | Terraform, Ansible | 📋 |
| Delivery | Docker, CI/CD | 📋 |
| Operations | Monitoring, observability, security | 📋 |

## Diagram
```mermaid
flowchart TB
    subgraph HOST["Dell Precision 7540 · VMware Workstation 26.0.0"]
        VMNET8["VMnet8 NAT · 192.168.82.0/24 · gw .2"]
        VMNET6["VMnet6 host-only · 10.10.10.0/24 · host .1"]
        subgraph VM["thewton · Ubuntu 26.04.1 LTS"]
            ENS33["ens33 · 192.168.82.147/24"]
            ENS34["ens34 · unconfigured"]
            SDA["sda 160 GiB · OS"]
            SDB["sdb 100 GiB · raw"]
            subgraph OS_PLANNED["Canonical OpenStack 2026.1 (PLANNED)"]
                CTRL["Control plane"]:::planned
                NOVA["Compute (Nova/KVM)"]:::planned
                NET["Networking (OVN)"]:::planned
                STOR["Storage"]:::planned
            end
        end
    end
    ENS33 --- VMNET8
    ENS34 --- VMNET6
    NET -.-> ENS34
    STOR -.-> SDB
    classDef planned stroke-dasharray: 5 5,fill:#f6f6f6,color:#666
```

## Key design choices
- **All-in-one node:** the smallest layout that still exercises the full OpenStack stack on one laptop. Trade-off: no high availability.
- **Network separation:** management traffic and the OpenStack provider network sit on different VMware networks. See [network-design.md](network-design.md).
- **Storage separation:** the OS and OpenStack storage are on different virtual disks. See [lab-design.md](lab-design.md).
- **Release alignment:** Ubuntu 26.04 LTS supports OpenStack 2026.1 and later only. See [installation-guide.md](installation-guide.md).

## Known resource considerations
- 12 vCPUs equal the host's 12 logical threads, so host/VM CPU contention is possible under load. This is monitored, not yet changed.
- ~23 GiB RAM for control plane plus instances. Instance density will be limited. ⚠️ Compare against Sunbeam 2026.1's published requirements.
