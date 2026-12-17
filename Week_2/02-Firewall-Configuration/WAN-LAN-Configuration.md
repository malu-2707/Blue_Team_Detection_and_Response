# WAN and LAN Configuration

## Objective

To configure WAN and LAN interfaces in pfSense Firewall for network communication and internal traffic management.

## WAN Configuration

- Interface: WAN
- Network Type: NAT
- Configuration: DHCP
- Purpose: Provides external network connectivity through VMware.

## LAN Configuration

- Interface: LAN
- Network Type: Host-only
- Configuration: Static IPv4
- Default LAN IP: 192.168.10.1/24
- Purpose: Provides an isolated network for internal testing systems.

## Configuration Steps

1. Open the pfSense console.
2. Assign the first network interface as WAN.
3. Assign the second network interface as LAN.
4. Configure WAN to obtain an IP address through DHCP.
5. Assign a static IPv4 address to the LAN interface.
6. Enable the LAN interface.
7. Verify the interface configuration.

## Verification

- Check WAN IP address assignment.
- Confirm the LAN IP address.
- Verify that both interfaces are active.
- Confirm that the LAN subnet is correctly configured.

## Result

WAN and LAN interfaces are configured to separate external and internal network traffic.
