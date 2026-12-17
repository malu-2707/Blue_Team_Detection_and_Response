# VMware Network Configuration

## Objective

To configure VMware virtual network adapters for pfSense Firewall deployment.

## Network Adapter Configuration

pfSense requires two network interfaces to separate external and internal network traffic.

### WAN – Network Adapter 1
- Network Type: NAT
- Purpose: Provides external network connectivity.
- Interface: WAN

### LAN – Network Adapter 2
- Network Type: Host-only
- Purpose: Creates an isolated internal testing network.
- Interface: LAN

## Virtual Machine Settings

- Memory: 2 GB
- Processors: 2 cores
- Hard Disk: 20 GB
- Network Adapters: 2

## Configuration Steps

1. Open VMware Workstation.
2. Select the pfSense virtual machine.
3. Open Virtual Machine Settings.
4. Configure Network Adapter 1 as NAT.
5. Add Network Adapter 2.
6. Configure Network Adapter 2 as Host-only.
7. Save the settings.
8. Start the pfSense virtual machine.

## Verification

- Confirm that both network adapters are connected.
- Verify WAN and LAN interface assignments in pfSense.
- Confirm that the LAN network remains isolated from the external network.

## Result

Two virtual network interfaces are configured to support WAN and LAN connectivity.
