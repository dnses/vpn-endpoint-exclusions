# VPN endpoint exclusion feeds

These two files combine five upstream IP-range feeds and refresh daily at 05:13 UTC through GitHub Actions. You can also run the updater manually from the Actions tab.

## GL.iNet GUI

Use this raw URL in the GL.iNet subscription URL field for the specified-domain/IP exclusion list:

`https://raw.githubusercontent.com/dnses/vpn-endpoint-exclusions/main/output/glinet-vpn-exclusions.txt`

The file contains one IP address or CIDR per line, with IPv4 and IPv6 entries. Use the router’s Detect/Update action and verify that the firmware accepts the imported entries.

## Surge

Add this to the Surge profile’s `[Rule]` section, above broader matching rules:

`RULE-SET,https://raw.githubusercontent.com/dnses/vpn-endpoint-exclusions/main/output/surge-vpn-ip-rules.list,DIRECT`

The linked file contains Surge `IP-CIDR` and `IP-CIDR6` rules. This sends matching traffic DIRECT from Surge; it does not by itself create a router-level VPN bypass.

## Sources and scope

The updater combines X4BNet’s VPN IPv4/IPv6 lists, X4BNet’s datacenter IPv4/IPv6 lists, and the IP/network column of millshre5’s VPN provider CSV. Entries are normalized and deduplicated. The datacenter feeds are broad and can include addresses that are not VPN endpoints, so using all five sources may cause unrelated cloud-hosted services to match. These feeds cover published IP ranges, not every VPN provider or VPN hostname worldwide.

Upstream sources:

- `https://raw.githubusercontent.com/X4BNet/lists_vpn/main/output/vpn/ipv4.txt`
- `https://raw.githubusercontent.com/X4BNet/lists_vpn/main/output/vpn/ipv6.txt`
- `https://raw.githubusercontent.com/X4BNet/lists_vpn/main/output/datacenter/ipv4.txt`
- `https://raw.githubusercontent.com/X4BNet/lists_vpn/main/output/datacenter/ipv6.txt`
- `https://raw.githubusercontent.com/millshre5/vpnips/main/vpn_ip_provider_list.csv`
