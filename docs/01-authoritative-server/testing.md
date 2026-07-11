# BIND9 Testing & Verification

Restart the BIND9 service to apply the zone configuration, then verify that DNS resolution is working from a client.

## 1. Restart the BIND9 Service

Restart the service so the new zone file is loaded:

```bash
sudo systemctl restart bind9
```

Confirm the service is active:

```bash
sudo systemctl status bind9
```

**Expected output:** The service status should indicate that BIND9 is running:

```
Active: active (running)
```

![BIND9 Service Restart](images/03-bind9-service-restart.png)

## 2. Verify DNS Functionality

On a client device configured to use the BIND9 server as its DNS resolver, open a browser and navigate to a hostname defined in the zone file, e.g. `printer.home.arpa`.

![Verification of DNS Functionality](images/05-verification-of-dns-functionality.png)

Successful resolution confirms the DNS server is answering queries correctly for the `home.arpa` zone.