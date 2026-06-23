# VLAN & Addressing Plan

| VLAN | Name     | Subnet           | Gateway      | Purpose                                  |
|------|----------|------------------|--------------|------------------------------------------|
| 10   | TRUSTED  | 10.10.10.0/24    | 10.10.10.1   | Workstations, admin laptop               |
| 20   | SERVERS  | 10.10.20.0/24    | 10.10.20.1   | Homelab servers, hypervisors             |
| 30   | LAB      | 10.10.30.0/24    | 10.10.30.1   | Throwaway / test VMs                     |
| 40   | IOT      | 10.10.40.0/24    | 10.10.40.1   | Smart-home / untrusted devices           |
| 99   | VPN      | 10.10.99.0/24    | 10.10.99.1   | WireGuard road-warrior clients           |

## Inter-VLAN policy (default deny)
- TRUSTED → any: allow
- SERVERS → TRUSTED: deny (servers initiate nothing inbound to trusted)
- LAB → SERVERS: allow only to specific ports (e.g. 443, 53)
- IOT → any internal: **deny** (Internet-only); DNS forced to 10.10.40.1
- VPN → TRUSTED, SERVERS: allow (split tunnel)

All rules enforced on OPNsense; IDS/IPS (Suricata) runs inline on WAN + LAN.
