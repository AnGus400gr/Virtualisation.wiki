# pfSense Firewall Configuration

## 1. Installation & Initial Setup
1. Connect to the physical Proxmox interface at `https://hyp-01.lab.ephec-ti.be` using your credentials (`stu03`).
2. Power on your firewall VM (`fwns0301`) and open the **Console** tab.
3. Install pfSense CE and assign the network interfaces:
   - **WAN** (`vtnet0`): Attached to `stuWan` (Static IP: `172.31.90.3/24`, Gateway/DNS: `172.31.90.254`).
   - **LAN / Management** (`vtnet1`): Attached to `stuMgm` (Static IP: `172.31.80.203/24`, no gateway, no DHCP).
   - **OPT1 / VMNet** (`vtnet2`): Attached to `stuVmNet`.

> **Note:** It is recommended in the GUI to rename the pfSense interface currently named `LAN` to `MGM` and `OPT1` to `VMNets` for clarity.

## 2. VLAN & Subnet Configuration for VMs
1. Go to **Interfaces > Assignments > VLANs** and create a VLAN with tag `30` on the parent interface `VMNets` (`vtnet2`).
2. Go back to **Interface Assignments**, add a new interface (`OPT2`) linked to `VLAN 30`.
3. Configure `OPT2` (VMNet subnetwork):
   - Enable interface and set description (e.g., `VMNet`).
   - IPv4 Configuration Type: **Static IPv4**.
   - IPv4 Address: `10.3.0.254/24` (acting as the gateway for your VMs).
4. Under **Firewall > Rules > OPT2**, create an "allow any/any" rule to permit routing and Internet access.
5. Under **Services > DHCP Server**, enable the DHCP server on the `OPT2` interface (pool range `10.3.0.10` to `10.3.0.100`). **Do not enable DHCP on other interfaces.**