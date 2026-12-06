# THEWTON Private Cloud & DevOps Engineering Lab

A hands-on private cloud and DevOps engineering environment built on **VMware Workstation** and **Canonical OpenStack (Sunbeam)**. It's used to practise and demonstrate cloud administration, infrastructure automation and DevOps tooling end to end.

> **Current status (6 Dec 2026): infrastructure prepared. OpenStack is not yet installed.**

## Why this exists
Cloud and DevOps skills are easiest to prove with a working environment that is built, broken and fixed from first principles. This lab is a self-hosted cloud where I can practise the full lifecycle: provisioning, configuration, deployment, monitoring and security. Every decision and failure is documented along the way.

## Architecture overview
A single Ubuntu 26.04 LTS VM (`thewton`) on a Dell Precision 7540 will run an all-in-one OpenStack node (control + compute + storage). It has two isolated networks, one for management and one for OpenStack's external/provider network, plus a dedicated raw disk for OpenStack storage.

```mermaid
flowchart TB
    subgraph HOST["Dell Precision 7540 · Ubuntu Desktop · VMware Workstation 26.0.0"]
        VMNET8["VMnet8 (NAT)<br/>192.168.82.0/24"]
        VMNET6["VMnet6 (host-only)<br/>10.10.10.0/24 · host 10.10.10.1<br/>DHCP off · NAT off"]
        subgraph VM["VM: THEWTON DATACENTRE (thewton)<br/>Ubuntu 26.04.1 LTS · 12 vCPU · ~23 GiB · nested VT-x"]
            ENS33["ens33 · 192.168.82.147/24"]
            ENS34["ens34 · UP, no IPv4"]
            SDA["/dev/sda 160 GiB · LVM root 150 GiB"]
            SDB["/dev/sdb 100 GiB · raw, reserved"]
            SUNBEAM["Canonical OpenStack 2026.1 (Sunbeam)<br/>PLANNED"]:::planned
            INST["OpenStack instances<br/>PLANNED"]:::planned
        end
    end
    INTERNET(("Internet"))
    ENS33 --- VMNET8 --- INTERNET
    ENS34 --- VMNET6
    SUNBEAM -.-> ENS34
    SUNBEAM -.-> SDB
    SUNBEAM -.-> INST
    classDef planned stroke-dasharray: 5 5,fill:#f6f6f6,color:#666
```
Solid boxes are implemented. Dashed boxes are planned. Details: [docs/architecture.md](docs/architecture.md)

## Hardware & virtualization
| | |
|---|---|
| Host | Dell Precision 7540 · Intel Core i7-9750H · Ubuntu Desktop |
| Hypervisor | VMware Workstation 26.0.0 |
| VM | `THEWTON DATACENTRE` / hostname `thewton` |
| Guest OS | Ubuntu 26.04.1 LTS (Resolute Raccoon) · kernel 7.0.0-44-generic |
| Resources | 12 vCPU · ~23 GiB RAM · 8 GiB swap · nested virtualization (VT-x) |
| Disks | `/dev/sda` 160 GiB (OS, LVM root 150 GiB) · `/dev/sdb` 100 GiB (OpenStack storage, raw) |

## Networking
| Interface | VMware network | Addressing | Role |
|---|---|---|---|
| `ens33` | VMnet8 NAT | `192.168.82.147/24`, gw `192.168.82.2` | Management, internet, packages |
| `ens34` | VMnet6 host-only | `10.10.10.0/24`, host `10.10.10.1`, no guest IP | OpenStack external/provider network |

Details: [docs/network-design.md](docs/network-design.md)

## Implementation status
| Component | Status |
|---|---|
| Host + VMware Workstation | ✅ Completed |
| VM provisioned (Ubuntu 26.04.1, 12 vCPU, ~23 GiB) | ✅ Completed |
| Nested virtualization | ✅ Completed |
| Management + provider networks | ✅ Completed |
| Provider network connectivity test | ✅ Completed |
| Root LV expansion (120 → 150 GiB) | ✅ Completed |
| Dedicated OpenStack disk attached | ✅ Completed (not yet consumed) |
| Pre-install VMware snapshot | ✅ Completed |
| Sunbeam release channel selection | 🔄 In progress (`2026.1/stable` not yet published) |
| OpenStack install / bootstrap | 📋 Planned |
| First instance, floating IPs | 📋 Planned |
| Terraform, Ansible, Docker, CI/CD | 📋 Planned |
| Monitoring, observability, security | 📋 Planned |

## Technology roadmap
1. OpenStack (Sunbeam) single-node bootstrap
2. Instances, provider network, floating IPs
3. Terraform provisioning against OpenStack
4. Ansible configuration management
5. Docker application deployment
6. CI/CD pipeline
7. Monitoring and observability
8. Cloud security hardening
9. Final architecture and live demonstration

## Evidence
Screenshots and raw command output are tracked in [docs/evidence.md](docs/evidence.md). Some evidence is still pending capture.

## Documentation
- [Architecture](docs/architecture.md)
- [Lab design](docs/lab-design.md)
- [Network design](docs/network-design.md)
- [Installation guide](docs/installation-guide.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Lessons learned](docs/lessons-learned.md)
- [Engineering log](docs/engineering-log.md)
- [Evidence index](docs/evidence.md)

## Author
**Mukasa Matthew**, Software | DevOps Engineer · Thewton Technologies
[GitHub](https://github.com/Mukasa-Matthew) · [LinkedIn](https://www.linkedin.com/in/mukasa-matthew-aa8048319) · [mukasamatthew.com](https://mukasamatthew.com)
