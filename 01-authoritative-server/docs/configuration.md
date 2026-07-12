# Authoritative DNS Configuration

Configure a static IP address for the DNS server, create a DNS zone with address records, and point a client device to the new server.

## 1. Static IP Configuration

Edit the netplan configuration file to replace DHCP with a static address:

```bash
sudo nano /etc/netplan/00-installater-config.yaml
```

Set `dhcp4` to `false` and define the static address, default route, and nameservers:

```yaml
network:
  version: 2
  ethernets:
    <your-interface-name>:
      dhcp4: false
      addresses:
        - <your-static-ip>/24
      routes:
        - to: default
          via: <your-gateway-ip>
      nameservers:
        addresses:
          - 8.8.8.8
          - 1.1.1.1
```

> Replace `<your-interface-name>` with your actual interface name (e.g. `eth0`, `enp0s3`), `<your-static-ip>` with the address you want to assign to this host (e.g. `192.168.8.3`), and `<your-gateway-ip>` with your network's router/default gateway address (e.g. `192.168.8.1`).

![Static IP Configuration](images/01-static-ip-configuration.png)

Apply the configuration:

```bash
sudo netplan apply
```

## 2. DNS Zone and Record Creation

### Define the zone

Add a new zone entry in `/etc/bind/named.conf.local`:

```bash
sudo nano /etc/bind/named.conf.local
```

```
zone "home.arpa" {
    type master;
    file "/etc/bind/db.home.arpa";
};
```

### Create the zone file

Create the zone file referenced above:

```bash
sudo nano /etc/bind/db.home.arpa
```

Add the SOA record, NS record, and A records for the network:

```
$TTL 86400

@ IN SOA ns1.home.arpa. admin.home.arpa. (
    2026070301
    3600
    1800
    604800
    86400
)

@ IN NS ns1.home.arpa.

ns1 IN A 192.168.8.3

printer IN A 192.168.8.2

router IN A 192.168.8.1
```

![DNS Zone and Record Creation](images/02-dns-zone-and-record-creation.png)

## 3. Apply and Restart Services

Restart the BIND9 service so the new zone configuration takes effect:

```bash
sudo systemctl restart bind9
```

Verify that the service is running:

```bash
sudo systemctl status bind9
```

Confirm the output shows `Active: active (running)`.

![Apply and Restart Services](images/03-bind9-service-restart.png)

## 4. Update Preferred DNS Server (Client)

On the client device (Windows), set the preferred DNS server to the Ubuntu server's static IP address configured above:

```
Preferred DNS server: 192.168.8.3
```

![Update Preferred DNS Server](images/04-update-preferred-dns-server.png)
