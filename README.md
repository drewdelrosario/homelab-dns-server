# BIND9 DNS Homelab

A multi-part homelab series building a private, fully self-hosted DNS hierarchy with BIND9 — an authoritative server, a root server, and a recursive resolver — all serving a shared `home.arpa` test zone independent of the public DNS root.

## Overview

Each project in this series builds on the last, layering a complete DNS hierarchy from the ground up: the [Authoritative Server](01-authoritative-server/README.md) holds the actual `home.arpa` records, the [Root Server](02-root-server/README.md) delegates to it as a private root (`.`) zone, and the [Recursive Server](03-recursive-server/README.md) resolves client queries by walking that private root → authoritative chain instead of the public DNS root. Together they replace the public root hierarchy entirely for the `home.arpa` namespace.

## Prerequisites

- A Debian or Ubuntu-based system with `sudo` privileges
- An available static IP address to assign to the DNS server
- A client device on the same network for DNS resolution testing
- An active internet connection to install required packages

## Architecture

| Host | IP Address | Role |
|---|---|---|
| `srv01` | `192.168.8.3` | Authoritative server for the `home.arpa` zone |
| `srv02` | `192.168.8.4` | Root server delegating `home.arpa` to `srv01` |
| `srv03` | `192.168.8.5` | Recursive resolver, configured with `srv02` as its root hint |

A client query for a `home.arpa` record hits `srv03`, which follows its root hint to `srv02` for delegation, then to `srv01` for the authoritative answer.

## Documentation

- **[Authoritative Server](01-authoritative-server/README.md)** — Installs BIND9 and serves the `home.arpa` zone directly.
- **[Root Server](02-root-server/README.md)** — Configures a private root (`.`) zone that delegates `home.arpa` to the authoritative server.
- **[Recursive Server](03-recursive-server/README.md)** — Configures a recursive resolver that uses the private root server's hint file instead of the public DNS root.
- **[Installation](common/installation.md)** — Shared BIND9 installation steps used across all three projects.

## Project Structure

```
homelab-dns-server/
├── 01-authoritative-server/
│   ├── README.md
│   └── docs/
│       ├── configuration.md
│       └── images/
│           ├── 01-static-ip-configuration.png
│           ├── 02-dns-zone-and-record-creation.png
│           ├── 03-bind9-service-restart.png
│           ├── 04-update-preferred-dns-server.png
│           └── 05-verification-of-dns-functionality.png
├── 02-root-server/
│   ├── README.md
│   └── docs/
│       ├── configuration.md
│       ├── troubleshooting.md
│       └── images/
│           ├── 01-root-zone-declaration.png
│           ├── 02-db-root-zone-file-creation.png
│           ├── 03-windows-client-dns-configuration.png
│           ├── 04-browser-test-nxdomain-error.png
│           ├── 05-bind9-config-fix-empty-zones-dnssec.png
│           └── 06-browser-test-successful-resolution.png
├── 03-recursive-server/
│   ├── README.md
│   └── docs/
│       ├── configuration.md
│       └── images/
│           ├── 01-change-root-hint-source.png
│           ├── 02-hint-file-records.png
│           ├── 03-start-and-restart-bind-services.png
│           ├── 04-disable-recursion-on-root-server.png
│           ├── 05-options-config.png
│           └── 06-successful-resolution.png
├── common/
│   └── installation.md
├── LICENSE
└── README.md
```

## Result

With all three projects complete, every device on the network resolves `*.home.arpa` hostnames through this fully private DNS hierarchy, with no dependency on the public internet's root servers or DNS infrastructure.