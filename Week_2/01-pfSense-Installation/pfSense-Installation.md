# pfSense Firewall Installation

## Objective

To deploy pfSense Firewall as a virtual network security appliance using VMware Workstation.

## Software Requirements

- VMware Workstation
- pfSense AMD64 ISO installer
- Minimum 2 GB RAM
- 2 CPU cores
- 20 GB virtual disk

## Installation Overview

1. Download the pfSense AMD64 ISO installer.
2. Extract the compressed ISO file if required.
3. Open VMware Workstation.
4. Create a new virtual machine.
5. Select the pfSense ISO as the installation media.
6. Allocate the required memory, processor and disk resources.
7. Configure two network adapters for WAN and LAN.
8. Start the virtual machine.
9. Follow the pfSense installation wizard.
10. Reboot the virtual machine after installation.

## Network Interfaces

- WAN: Connects the firewall to the external network.
- LAN: Connects internal testing systems to the firewall.

## Verification

After installation:

- Confirm that pfSense boots successfully.
- Verify WAN and LAN interface assignments.
- Check the firewall console for the LAN IP address.
- Confirm access to the WebGUI from the LAN network.

## Result

pfSense Firewall is deployed successfully in VMware and ready for initial network configuration.

## Evidence

Screenshots will be added after completing the installation.
