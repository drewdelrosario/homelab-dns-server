# Root DNS Server

Documentation for configuring a self-hosted BIND9 server as a private root (`.`) DNS server, delegating the `home.arpa` zone to an existing authoritative server so devices resolve local hostnames without relying on the public DNS root.

## Overview

This project configures a BIND9 server to act as the root (`.`) zone for the private network, replacing the public DNS root hierarchy entirely. It declares a master root zone, delegates `home.arpa` to the authoritative server via an NS and glue record, and points a client device at the new root server. Troubleshooting covers BIND9's automatic empty zones and DNSSEC validation, both of which block resolution of an unsigned local zone.

## Prerequisites

- Finished [01-authoritative-server](../01-authoritative-server/README.md), or have any authoritative DNS server already serving `home.arpa`.

## Documentation

- **[Installation](../common/installation.md)** — Install BIND9 and its utilities, and verify the service is running.
- **[Configuration](docs/configuration.md)** — Declare the root zone, create `db.root` with the delegation and glue records, point a client to the new root server, and disable empty zones and DNSSEC validation.
- **[Troubleshooting](docs/troubleshooting.md)** — Diagnose and resolve the `home.arpa` resolution failure caused by empty zones and DNSSEC validation.

## Project Structure

```
02-authoritative-server/
├── README.md
└── docs/
    ├── configuration.md
    ├── troubleshooting.md
    └── images/
        ├── 01-root-zone-declaration.png
        ├── 02-db-root-zone-file-creation.png
        ├── 03-windows-client-dns-configuration.png
        ├── 04-browser-test-nxdomain-error.png
        ├── 05-bind9-config-fix-empty-zones-dnssec.png
        └── 06-browser-test-successful-resolution.png
```

## Result

Once configured, DNS queries for `home.arpa` records resolve through the private root chain — client → root server → authoritative server — with no dependency on the public DNS root hierarchy.

![Successful Root Zone Resolution](docs/images/06-browser-test-successful-resolution.png)