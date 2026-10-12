# Proxmox Hypervisor Configuration (Group 3)

## 1. Installation
1. Start your first hypervisor VM (`hyps0301`) from the physical Proxmox GUI.
2. Choose GUI installation, select the **8GB disk**, and configure the network interface connected to `stuMgm`:
   - IP: `172.31.80.3/24`
   - Gateway & DNS: `172.31.80.254`
   - FQDN: `hyps0301.lab.ephec-ti.be`

## 2. Network Bridges
Log into your new Proxmox GUI (`https://172.31.80.3:8006`):
1. Navigate to your node's **Network** tab and create a Linux Bridge named `vmnets`:
   - **Do not** assign an IP address to it.
   - Check **VLAN aware**.
   - Link it to the physical interface connected to `stuVmNet` (e.g., `ens19`).
   - Apply configuration.

## 3. Storage & ISO Images
1. Go to **Disks > ZFS** and create a ZFS volume in **RAID 1 (Mirror)** using the two available disks (`/dev/vdb` and `/dev/vdc`).
2. Under local storage, go to **ISO Images** and download/upload the Debian Netinst ISO (`debian-13.1.0-amd64-netinst.iso`).