# Recursive Resolver Configuration

Configure the BIND9 server to act as the private recursive resolver for the network, using a custom root hint file to reach the private root server instead of the public DNS root, and take over the recursion role previously handled by the root server.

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

> Replace `<your-interface-name>` with your actual interface name (e.g. `eth0`, `enp0s3`), `<your-static-ip>` with the address you want to assign to this host (e.g. `192.168.8.5`), and `<your-gateway-ip>` with your network's router/default gateway address (e.g. `192.168.8.1`).

Apply the configuration:

```bash
sudo netplan apply
```

## 2. Custom Root Hint Configuration

Edit `/etc/bind/named.conf.root-hint` and change the zone file path to point to a custom root hints file instead of the default internet root server list:

```bash
sudo nano /etc/bind/named.conf.root-hint
```

```
zone "." {
    type hint;
    file "/etc/bind/root.hint";
};
```

> By default, this zone points to `/usr/share/dns/root.hints`, which lists the public internet root servers. Pointing it to a custom `/etc/bind/root.hint` file instead lets this resolver reach the private root server for the network rather than the public root hierarchy.

![Change Root Hint Source](images/01-change-root-hint-source.png)

## 3. Root Hint File Creation

Create the custom root hint file referenced above:

```bash
sudo nano /etc/bind/root.hint
```

Add an NS record and an A record pointing to the private root server:

```
. 3600 IN NS ns1.
ns1. 3600 IN A 192.168.8.4
```

![Root Hint File Records](images/02-hint-file-records.png)

## 4. Start Chain Services and Restart

Make sure the authoritative server (`192.168.8.3`) and root server (`192.168.8.4`) are running, then restart BIND9 on this server to load the new configuration:

```bash
sudo systemctl restart bind9
```

![Start and Restart BIND Services](images/03-start-and-restart-bind-services.png)

## 5. Disable Recursion on the Root Server

The [root server project](../../02-root-server/README.md) previously doubled as the recursive resolver. Since this project takes over that role, recursion is disabled on the root server (`192.168.8.4`) so it only serves its authoritative root duties:

```bash
sudo nano /etc/bind/named.conf.options
```

```
options {
    directory "/var/cache/bind";

    recursion no;
};
```

![Disable Recursion on Root Server](images/04-disable-recursion-on-root-server.png)

## 6. Recursive Resolver Options

Configure this server's `/etc/bind/named.conf.options` to handle recursion for clients, with empty zones and DNSSEC validation disabled so the private `home.arpa` hierarchy resolves correctly:

```bash
sudo nano /etc/bind/named.conf.options
```

```
options {
    directory "/var/cache/bind";

    recursion yes;
    dnssec-validation no;
    empty-zones-enable no;
};
```

> `recursion yes;` is BIND9's default behavior and can be omitted; it's included here for clarity.

![Options Configuration](images/05-options-config.png)