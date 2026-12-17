# WebGUI Administrator Access Control

## Objective

To secure the pfSense WebGUI by restricting administrator access to authorized systems and users.

## Overview

The pfSense WebGUI provides an interface for managing firewall settings, network interfaces, security policies and monitoring.

Restricting access helps prevent unauthorized firewall administration.

## Security Configuration

- Interface: LAN
- Management Service: HTTPS
- Authentication: Administrator credentials
- Access Policy: Authorized systems only
- WAN Management Access: Disabled

## Configuration Steps

1. Log in to the pfSense WebGUI.
2. Navigate to System → User Manager.
3. Review the administrator account.
4. Change the default password to a strong password.
5. Navigate to System → Advanced → Admin Access.
6. Configure HTTPS for WebGUI access.
7. Restrict management access to the authorized LAN network.
8. Review firewall rules to ensure WAN access to the WebGUI is blocked.
9. Save and apply the configuration.

## Validation

- Access the WebGUI from an authorized LAN client.
- Verify that administrator authentication works.
- Confirm that unauthorized systems cannot access the management interface.
- Verify that WebGUI access is not exposed through WAN.

## Security Considerations

- Use strong administrator passwords.
- Avoid sharing administrator credentials.
- Do not expose the WebGUI directly to the internet.
- Use HTTPS for secure management sessions.

## Result

Administrator access is protected through authentication, HTTPS and network-level access restrictions.
