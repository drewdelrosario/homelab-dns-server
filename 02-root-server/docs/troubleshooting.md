# Root DNS Troubleshooting

Diagnose and resolve a `home.arpa` resolution failure caused by BIND9's automatic empty zones and DNSSEC validation.

## 1. Symptom: home.arpa Records Fail to Resolve

Querying records under `home.arpa` (e.g. `router.home.arpa`) returned an error, while records added directly under the root zone resolved successfully. This isolated the problem to the `home.arpa` zone specifically rather than the root configuration.

Running `Resolve-DnsName` in PowerShell against `home.arpa` returned unrelated results referencing `prisoner.iana.org`:

```powershell
Resolve-DnsName router.home.arpa
```

This pointed to BIND9's automatically generated empty zones, which intercept resolution for a set of reserved namespaces (including `home.arpa`) before the recursive resolver ever reaches the locally configured zone.

![home.arpa Resolution Failure](images/04-browser-test-nxdomain-error.png)

## 2. Fix: Disable Empty Zones and DNSSEC Validation

Disabling the automatic empty zones freed up `home.arpa` for the local zone to answer, but resolution still failed with a DNS server failure. This was traced to DNSSEC validation: the recursive resolver validates responses using digital signatures, and since the `home.arpa` zone is served by a local authoritative server with no DNSSEC signing, its responses were treated as unverifiable and blocked.

Both settings are disabled together in `/etc/bind/named.conf.options`:

```bash
sudo nano /etc/bind/named.conf.options
```

```
options {
    ...
    empty-zones-enable no;
    dnssec-validation no;
    ...
};
```

![Empty Zones and DNSSEC Validation Fix](images/05-bind9-config-fix-empty-zones-dnssec.png)