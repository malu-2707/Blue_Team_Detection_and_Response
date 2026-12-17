# GeoIP Country Blocking

## Objective

To implement country-based IP filtering using pfBlockerNG to restrict network traffic from selected geographical locations.

## Overview

GeoIP filtering identifies IP addresses based on their geographical location. pfBlockerNG uses GeoIP databases to create firewall blocking rules for selected countries.

## Configuration

- Package: pfBlockerNG
- Feature: IP Filtering
- Blocking Method: GeoIP
- Example Country: Netherlands
- Action: Deny

## Configuration Steps

1. Open pfSense WebGUI.
2. Navigate to Firewall → pfBlockerNG → IP.
3. Enable IP filtering.
4. Open the IPv4 configuration section.
5. Create a new alias or rule for country-based filtering.
6. Select the GeoIP country database.
7. Choose Netherlands as the example country.
8. Configure the blocking action.
9. Save and apply the configuration.
10. Run the pfBlockerNG update process.

## Validation

- Check the GeoIP configuration status.
- Verify that the selected country appears in the generated blocking list.
- Review firewall and pfBlockerNG logs for matching blocked traffic.
- Confirm that permitted network traffic continues to work.

## Security Considerations

- GeoIP databases may not always identify locations accurately.
- IP addresses can be reassigned or associated with different countries.
- Country blocking should be applied carefully to avoid blocking legitimate services.

## Result

GeoIP-based filtering is configured to restrict traffic associated with the selected country.
