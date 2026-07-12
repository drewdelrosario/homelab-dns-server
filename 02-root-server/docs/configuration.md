# Root DNS Configuration

Configure the BIND9 server to act as the authoritative root ("." ) zone for the private network, delegate the `home.arpa` zone via a glue record, point a client device to the new root server, and correct resolver options for local root zone operation.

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

> Replace `<your-interface-name>` with your actual interface name (e.g. `eth0`, `enp0s3`), `<your-static-ip>` with the address you want to assign to this host (e.g. `192.168.8.4`), and `<your-gateway-ip>` with your network's router/default gateway address (e.g. `192.168.8.1`).

## 2. Root Zone Declaration

Add a zone entry for the root zone in `/etc/bind/named.conf.local`, setting the type to `master` and pointing it to a new zone file:

```bash
sudo nano /etc/bind/named.conf.local
```

```
zone "." {
    type master;
    file "/etc/bind/db.root";
};
```

> **Note:** By default, BIND9 ships this declaration in `named.conf.root-hints` as a `type hint` zone. Since this zone now serves as `master` rather than a hint, it was renamed to `named.conf.root`. Using `named.conf.local` works just as well — this zone was in fact later moved there during configuration. Either filename works, since all included files are merged into a single configuration when BIND9 loads `named.conf`.

## 3. Root Zone File Creation

Create the `db.root` zone file referenced above:

```bash
sudo nano /etc/bind/db.root
```

Add the SOA record, an NS record for the root zone itself, an NS record delegating `home.arpa`, and a glue record resolving `ns1.home.arpa`:

```
$TTL 86400

@ IN SOA ns1. admin. (
    2026070301
    3600
    1800
    604800
    86400
)

@ IN NS ns1.
ns1 IN A 192.168.8.4

home.arpa. IN NS ns1.home.arpa.
ns1.home.arpa. IN A 192.168.8.3
```

![Root Zone File Creation](images/02-db-root-zone-file-creation.png)

## 4. Windows Client DNS Configuration

On the client device (Windows), set the preferred DNS server to the root server's static IP address:

```
Preferred DNS server: 192.168.8.4
```

![Windows Client DNS Configuration](images/03-windows-client-dns-configuration.png)

## 5. Disable Empty Zones and DNSSEC Validation

Edit `/etc/bind/named.conf.options` to disable the built-in empty zones and DNSSEC validation, both of which conflict with serving a local root zone:

```bash
sudo nano /etc/bind/named.conf.options
```

```
options {
    directory "/var/cache/bind";

    empty-zones-enable no;
    dnssec-validation no;
};
```

Restart BIND9 so the updated options take effect:

```bash
sudo systemctl restart bind9
```

![Fix Empty Zones and DNSSEC Validation](images/05-bind9-config-fix-empty-zones-dnssec.png)