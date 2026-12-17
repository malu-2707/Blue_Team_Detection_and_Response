# pfBlockerNG Logs and Reports

## Objective

To monitor pfBlockerNG filtering activity and verify that GeoIP and DNSBL security policies are functioning correctly.

## Overview

pfBlockerNG provides logging and reporting features to monitor blocked IP addresses, DNS requests and filtering events.

These reports help administrators understand the effectiveness of network filtering policies.

## Monitoring Features

- IP Blocking Logs
- GeoIP Filtering Events
- DNSBL Domain Blocking Logs
- Blocked IP Addresses
- DNS Request Activity

## Monitoring Steps

1. Log in to pfSense WebGUI.
2. Navigate to Firewall → pfBlockerNG.
3. Open the Reports or Alerts section, depending on the installed version.
4. Review IP filtering events.
5. Examine GeoIP-related blocked traffic.
6. Review DNSBL blocked domain requests.
7. Check timestamps, source addresses and domain names.
8. Verify that the configured filtering policies are active.

## Security Event Validation

- Confirm that selected country IP ranges are included in the blocking lists.
- Check whether matching traffic is blocked.
- Verify that configured website domains appear in DNSBL logs.
- Confirm that legitimate network traffic remains accessible.

## Result

pfBlockerNG reports provide visibility into IP filtering, GeoIP blocking and DNSBL activity, supporting firewall security monitoring.
