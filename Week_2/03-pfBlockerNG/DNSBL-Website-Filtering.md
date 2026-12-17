**# DNSBL Website Filtering

## Objective

To configure DNS-based blocking using pfBlockerNG DNSBL to restrict access to specified websites.

## Overview

DNSBL (DNS-based Block List) blocks access to selected domains by preventing their DNS resolution.

It helps restrict unwanted websites and domains within the internal network.

## Configuration

- Package: pfBlockerNG
- Feature: DNSBL
- Example Domains:
  - facebook.com
  - chat.com
- Blocking Method: DNS-based filtering

## Configuration Steps

1. Open pfSense WebGUI.
2. Navigate to Firewall → pfBlockerNG → DNSBL.
3. Enable DNSBL.
4. Configure the DNSBL settings.
5. Add a custom domain block list.
6. Enter the domains to be blocked.
7. Save the configuration.
8. Apply changes and reload DNSBL.
9. Ensure LAN clients use the pfSense DNS resolver.

## Validation

1. Open a browser on a LAN client.
2. Visit a configured blocked domain.
3. Verify that the domain does not resolve or displays a blocking response.
4. Check pfBlockerNG DNSBL logs.
5. Confirm that permitted websites remain accessible.

## Security Considerations

- DNSBL filtering works only when clients use the configured DNS service.
- DNS-over-HTTPS and external DNS services may bypass DNS-based filtering.
- Domain blocking does not block every possible IP-based connection to a website.

## Result

DNSBL is configured to restrict access to selected websites through DNS filtering.**
