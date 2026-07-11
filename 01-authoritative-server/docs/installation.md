# BIND9 Installation

Install BIND9, a widely used open-source DNS server, along with its command-line utilities.

## Installation Steps

### 1. Update the package list

Refresh the local package index so you install the latest available version:

```bash
sudo apt update
```

### 2. Install BIND9 and BIND9 utilities

Install the core DNS server package along with `bind9-utils`, which provides supporting command-line tools (e.g. `rndc`, `named-checkconf`, `named-checkzone`):

```bash
sudo apt install bind9 bind9-utils
```

### 3. Verify the service is running

Check the status of the `bind9` service:

```bash
sudo systemctl status bind9
```

**Expected output:** The service status should indicate that BIND9 is running:

```
Active: active (running)
```

BIND9 is now installed and the service is running.