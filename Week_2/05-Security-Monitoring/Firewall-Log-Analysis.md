# Firewall Log Analysis

## Objective

To monitor and analyze firewall events in pfSense to identify blocked connections, permitted traffic and suspicious network activity.

## Overview

pfSense maintains firewall logs that record network traffic and rule-matching events.

Log analysis helps administrators understand network activity and investigate potential security incidents.

## Log Monitoring

Navigate to Status → System Logs → Firewall.

Important log fields:

- Timestamp: Date and time of the event.
- Interface: Network interface where traffic was observed.
- Source IP: Origin of the connection.
- Destination IP: Target address.
- Protocol: TCP, UDP or ICMP.
- Action: Pass or Block.

## Monitoring Steps

1. Log in to pfSense WebGUI.
2. Navigate to Status → System Logs → Firewall.
3. Review incoming and outgoing traffic.
4. Identify blocked connection attempts.
5. Examine source and destination IP addresses.
6. Review firewall rule descriptions.
7. Investigate repeated or suspicious events.

## Security Event Analysis

Look for:

- Repeated blocked connection attempts.
- Unexpected inbound traffic.
- Connections involving restricted IP addresses.
- Unusual network communication.
- Traffic matching security filtering rules.

## Result

Firewall logs provide visibility into network activity and help identify potential security events.
