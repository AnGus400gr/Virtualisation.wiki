# Network Architecture & Addressing

## Infrastructure Diagram
Our infrastructure relies on three core devices: two Proxmox hypervisors (`hypsGID01`, `hypsGID02`) and a pfSense firewall (`fwnsGID01`). 

## Addressing Scheme (Group 3)

| Equipment / Interface | Network Name / Role | IP Address / Configuration |
| :--- | :--- | :--- |
| **Jump Server** | RDP Access | `193.190.65.82:33891` |
| **pfSense Firewall (`fwns0301`)** | WAN (`stuWan`) | `173.31.90.3/24` (Gateway: `172.31.90.254`) |
| **pfSense Firewall (`fwns0301`)** | LAN / Management (`stuMgm`) | `172.31.80.203/24` |
| **pfSense Firewall (`fwns0301`)** | OPT2 / VMNet (VLAN `30`) | `10.3.0.254/24` (VMs Gateway) |
| **Proxmox Hypervisor (`hyps0301`)** | Management (`stuMgm`) | `172.31.80.3/24` (Gateway/DNS: `172.31.80.254`) |
| **VMNet DHCP Pool** | Subnet `10.3.0.0/24` | `10.3.0.10` to `10.3.0.100` |

## Layer 2 Zones (L2)
The shared environment utilizes several L2 zones:
- **`stuMgm`**: Management network used to access hypervisors and the firewall.
- **`stuVmNet`**: Network providing connectivity for virtual machines.
- **`stuWan`**: WAN connectivity providing Internet access to the infrastructure.
- **`stuMig` & `stuSan`**: Dedicated interfaces for hypervisor clustering and SAN storage (used in subsequent labs).

## VLAN Segmentation
Since L2 zones are shared among student groups, traffic is segregated using dedicated VLANs. 
- **VLAN ID**: `3O`.