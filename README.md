# Provider-published VPN server IP lists

This repository builds two outputs from the ten provider-specific IP files in [Joe12387/open-source-vpn-ip-lists](https://github.com/Joe12387/open-source-vpn-ip-lists). The updater runs daily at 13:13 UTC and can also be started manually from GitHub Actions.

The build no longer uses X4BNet VPN/datacenter ranges or the millshre5 CSV. It does not merge broad datacenter or ASN ranges into these outputs.

## Sources

Each upstream file is a plain-text list of individual IP addresses:

- [AirVPN](https://raw.githubusercontent.com/Joe12387/open-source-vpn-ip-lists/master/airvpn.txt)
- [IVPN](https://raw.githubusercontent.com/Joe12387/open-source-vpn-ip-lists/master/ivpn.txt)
- [Mullvad](https://raw.githubusercontent.com/Joe12387/open-source-vpn-ip-lists/master/mullvad.txt)
- [NordVPN](https://raw.githubusercontent.com/Joe12387/open-source-vpn-ip-lists/master/nordvpn.txt)
- [OVPN.com](https://raw.githubusercontent.com/Joe12387/open-source-vpn-ip-lists/master/ovpn.txt)
- [Private Internet Access](https://raw.githubusercontent.com/Joe12387/open-source-vpn-ip-lists/master/pia.txt)
- [ProtonVPN](https://raw.githubusercontent.com/Joe12387/open-source-vpn-ip-lists/master/protonvpn.txt)
- [RiseupVPN](https://raw.githubusercontent.com/Joe12387/open-source-vpn-ip-lists/master/riseupvpn.txt)
- [Surfshark](https://raw.githubusercontent.com/Joe12387/open-source-vpn-ip-lists/master/surfshark.txt)
- [Windscribe](https://raw.githubusercontent.com/Joe12387/open-source-vpn-ip-lists/master/windscribe.txt)

## GL.iNet GUI

Use this raw URL in the GL.iNet subscription URL field for the specified-domain/IP exclusion list:

https://raw.githubusercontent.com/dnses/vpn-endpoint-exclusions/main/output/glinet-vpn-exclusions.txt

The file has one IP host route per line. IPv4 addresses use /32 and IPv6 addresses use /128; it contains no aggregated network ranges. Confirm that the router firmware accepts the imported entries.

## Surge

Add this to the Surge profile’s [Rule] section, above broader matching rules:


```RULE-SET,https://raw.githubusercontent.com/dnses/vpn-endpoint-exclusions/main/output/surge-vpn-ip-rules.list,DIRECT
```
The rule set contains Surge IP-CIDR and IP-CIDR6 host routes (/32 and /128). Matching traffic goes DIRECT in Surge. This does not itself create a router-level VPN bypass.

## Scope and limitations

These are IP lists for the VPN services represented by the upstream project, based on provider-published server data. They are IP-only lists, not domain lists. Coverage is not exhaustive, upstream snapshots can lag provider changes, and an IP can be reassigned or shared. A match indicates an address listed for a VPN service; it is not proof that a particular connection is VPN traffic.
