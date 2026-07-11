# Authoritative DNS Server

Documentation for setting up a self-hosted BIND9 DNS server on Ubuntu, providing local name resolution for devices on the home network through a custom `home.arpa` zone.

## Overview

This project installs BIND9 on an Ubuntu server, assigns it a static IP address, and defines a local DNS zone (`home.arpa`) with address records for devices on the network (e.g. the server itself, a printer, and the router). A client device is then pointed at the server so it resolves those hostnames instead of relying on an external DNS provider.

## Prerequisites

- A Debian or Ubuntu-based system with `sudo` privileges
- An available static IP address to assign to the DNS server
- A client device on the same network for DNS resolution testing
- An active internet connection to install required packages

## Documentation

Follow the guides in order:

1. **[Installation](installation.md)** — Install BIND9 and its utilities, and verify the service is running.
2. **[Configuration](configuration.md)** — Set a static IP, create the `home.arpa` zone and its records, and point a client to the new DNS server.
3. **[Testing & Verification](testing.md)** — Restart BIND9 and confirm DNS resolution works from a client.

## Project Structure

```
01-authoritative-server/
└── docs/
    ├── README.md
    ├── installation.md
    ├── configuration.md
    ├── testing.md
    └── images/
        ├── 01-static-ip-configuration.png
        ├── 02-dns-zone-and-record-creation.png
        ├── 03-bind9-service-restart.png
        ├── 04-update-preferred-dns-server.png
        └── 05-verification-of-dns-functionality.png
```

## Result

Once complete, devices on the network can resolve local hostnames such as `printer.home.arpa` or `router.home.arpa` through the BIND9 server instead of relying solely on external DNS.