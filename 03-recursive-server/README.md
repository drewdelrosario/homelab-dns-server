# Recursive DNS Server

Documentation for configuring a self-hosted BIND9 server as the private network's recursive resolver, using a custom root hint file to reach the private root server instead of the public DNS root.

## Overview

This project configures a BIND9 server to act as the recursive resolver for the network, taking over the recursion role previously handled by the root server. It points BIND9 at a custom root hint file referencing the private root server, disables recursion on the root server now that this project owns that role, and resolves client queries by walking the private root → authoritative delegation chain instead of the public DNS root.

## Prerequisites

- Finished [02-root-server](../02-root-server/README.md), since this project's root hint delegates to it.

## Documentation

- **[Installation](../common/installation.md)** — Install BIND9 and its utilities, and verify the service is running.
- **[Configuration](docs/configuration.md)** — Set a static IP, point BIND9 at a custom root hint file, create the hint records for the private root server, disable recursion on the root server, and configure this server's resolver options.

## Project Structure

```
03-root-server/
├── README.md
└── docs/
    ├── configuration.md
    └── images/
        ├── 01-change-root-hint-source.png
        ├── 02-hint-file-records.png
        ├── 03-start-and-restart-bind-services.png
        ├── 04-disable-recursion-on-root-server.png
        ├── 05-options-config.png
        └── 06-successful-resolution.png
```

## Result

Once configured, client queries resolve through the full private chain — client → recursive resolver (`192.168.8.5`) → root server (`192.168.8.4`) → authoritative server (`192.168.8.3`) — with no dependency on the public DNS root hierarchy. Verified via PowerShell:

```powershell
Resolve-DnsName router.home.arpa -Server 192.168.8.5
```

The query resolves successfully, with the answer traced back to the authoritative server (`192.168.8.3`) and reached through the root server's hint delegation.

![Successful Resolution](docs/images/06-successful-resolution.png)