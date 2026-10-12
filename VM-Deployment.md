# Virtual Machine Deployment & Validation

## 1. Deploying a Debian VM
Create a new Virtual Machine in Proxmox with the following parameters:
- **OS**: Select the downloaded Debian ISO image.
- **System / Disks**: Set disk size to **8 GB** and choose **VirtIO Block** as the bus/device.
- **CPU / Memory**: Default parameters (or 2GB RAM / 1-2 cores).
- **Network**: Attach to bridge `vmnets`, disable the Proxmox firewall, and enter your VLAN tag (`30`).

## 2. Validation
1. Start the Debian VM and complete the standard installation.
2. Verify that the VM successfully receives an IP address via DHCP from the pfSense firewall (`10.3.0.x`).
3. Test connectivity by pinging an external address (e.g., `www.google.com`) from the VM to confirm full Internet access.