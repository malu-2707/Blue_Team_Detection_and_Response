# pfBlockerNG Installation and Configuration

## Objective

To install and configure pfBlockerNG in pfSense for IP-based and DNS-based network filtering.

## Overview

pfBlockerNG is a pfSense package used to manage network filtering and blocking.

It provides:

- GeoIP-based country blocking.
- IP address and network filtering.
- DNSBL-based domain blocking.
- Filtering logs and reports.

## Installation Steps

1. Log in to the pfSense WebGUI.
2. Navigate to System → Packages → Available Packages.
3. Search for pfBlockerNG-devel or the currently supported pfBlockerNG package.
4. Select Install.
5. Wait for the installation to complete.
6. Open Firewall → pfBlockerNG.
7. Enable pfBlockerNG.
8. Save the configuration.

## Initial Configuration

- Enable IP filtering when required.
- Enable DNSBL for domain filtering.
- Configure update intervals.
- Review the available filtering settings.
- Apply changes.

## Verification

- Confirm that pfBlockerNG is installed.
- Check that its configuration page is accessible.
- Verify that the package services are running.

## Result

pfBlockerNG is installed and prepared for GeoIP and DNSBL security configuration.
