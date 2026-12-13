# Firewall and isolation lab

I built a small network with a firewall in the middle, an attacker machine on one side and a target machine on the other, and proved the target is isolated. Everything runs as VirtualBox VMs on one laptop.

## Goal

- Put an OPNsense firewall between an attacker network and a targets network.
- Let the attacker reach the targets and the internet.
- Stop the targets from reaching anything except what I allow.
- Prove it with five tests, then watch the traffic in Wireshark.

## The design

![Network map: three VMs running and the firewall's three adapters](firewall-isolation-lab/p3-01-network-map.png)

The firewall VM has three virtual network cards (adapters). Each one is a separate network:

| VirtualBox adapter | OPNsense interface | Name | Network | Firewall address | DHCP range |
| --- | --- | --- | --- | --- | --- |
| Adapter 1, Bridged | em0 | WAN | my home network | 192.168.x.x from the home router | none |
| Adapter 2, Internal | em1 | ATTACKER | `attacker-net` | 10.10.20.1/24 | 10.10.20.100 to .200 |
| Adapter 3, Internal | em2 | TARGETS | `targets-net` | 10.10.30.1/24 | 10.10.30.100 to .200 |

- Kali Linux sits on `attacker-net` and got `10.10.20.180`.
- `linux-target` (Ubuntu 24.04, a full clone of my test VM) sits on `targets-net` and got `10.10.30.154`.
- The two internal networks never touch each other or my PC. Every packet between them goes through the firewall rules.

![OPNsense interfaces overview with the addresses](firewall-isolation-lab/p3-02-interfaces.png)

## Build

1. Created the firewall VM with the three adapters and installed OPNsense.
2. Fixed the interface assignment to WAN `em0`, ATTACKER `em1`, TARGETS `em2` and set the addresses.
3. Turned on DHCP for both internal networks.
4. Put Kali on `attacker-net` and opened the OPNsense web page from Kali.
5. Made `linux-target` as a full clone with new MAC addresses and put it on `targets-net`.
6. Wrote the TARGETS firewall rules.

## The TARGETS rules

![The TARGETS rules page](firewall-isolation-lab/p3-03-targets-rules.png)

Rules are checked from top to bottom, the first match wins, and anything that matches nothing is dropped.

| # | Action | Match | Why |
| --- | --- | --- | --- |
| 1 | Pass | TCP to `WAZUH_SERVER`, ports 1514-1515 | the Wazuh agent reports to the SIEM |
| 2 | Pass (off) | to the firewall itself, port 53 | update window only: DNS |
| 3 | Pass (off) | TCP to public addresses on 80 and 443 | update window only: web downloads |
| 4 | Pass | UDP, any source, port 67 | DHCP |
| 5 | Block, log | everything else from the targets | default block |

Rules 2 and 3 stay off. I only turn them on for an update window, then off again.

## A problem I hit: the target got no address

`linux-target` was on `targets-net` but had no `10.10.30.x` address. The firewall log (Firewall > Log Files > Live View, filtered on TARGETS) showed the cause: the machine was sending a DHCP request from `0.0.0.0` to `255.255.255.255` on UDP port 67, and the firewall was blocking it.

Why my rules missed it:
- A machine with no address uses `0.0.0.0` as its source, which is not inside `TARGETS net`, so the block rule never matched either.
- It broadcasts to everyone, so it is not addressed to the firewall itself.
- Nothing matched, so the built-in default deny dropped it.

Fix:
1. Added rule 4, which allows UDP to port 67.
2. After the log turned green there was still no address, so I checked Dnsmasq. The Interface box listed only ATTACKER. I added TARGETS and saved.
3. Ran `sudo networkctl renew enp0s3` on `linux-target` and it received `10.10.30.154`.

![Dnsmasq interfaces: ATTACKER and TARGETS selected](firewall-isolation-lab/p3-05-dnsmasq-interfaces.png)

What I learned: firewall rules are checked before a request reaches the DHCP server, and a DHCP server only answers on the interfaces it has been told to listen on.

## The five isolation tests

![Kali tests: replies from linux-target and the internet](firewall-isolation-lab/p3-06a-kali-tests.png)

![linux-target tests: every ping lost](firewall-isolation-lab/p3-06b-target-tests.png)

| # | From | Command | Expected | Result |
| --- | --- | --- | --- | --- |
| 1 | Kali | `ping -c 3 10.10.30.154` | replies | passed |
| 2 | Kali | `ping -c 3 8.8.8.8` | replies | passed |
| 3 | `linux-target` | `ping -c 3 -W 2 10.10.20.180` | no reply | passed |
| 4 | `linux-target` | ping the home router | no reply | passed |
| 5 | `linux-target` | `ping -c 3 -W 2 8.8.8.8` | no reply | passed |

Kali can start conversations in both directions because the ATTACKER interface allows it, and the replies come back through TARGETS as part of the same conversation. The target can only start the few conversations the rules list.

## What the traffic looks like (Wireshark on Kali)

**Ping.** Each ping is one request and one reply, matched by `seq`. The reply arrives with TTL 63 where it left at 64, because it crossed one router: the firewall. The Ethernet destination was the firewall's MAC address, not `linux-target`'s, because Kali hands the packet to its gateway. `ip neigh` on Kali confirmed the same MAC.

![Wireshark: ICMP ping request and reply](firewall-isolation-lab/p3-07-wireshark-icmp.png)

**DNS.** Kali's question goes to the firewall (`10.10.20.1`), not to a public server, because DHCP told Kali to use its gateway as its DNS server. The answer comes back from port 53. An `A` record gives an IPv4 address and an `AAAA` record gives an IPv6 address.

![Wireshark: DNS query and response for archive.ubuntu.com](firewall-isolation-lab/p3-08-wireshark-dns.png)

**Secure web connection.** The Client Hello shows `SNI=archive.ubuntu.com` and goes to one of the addresses from the DNS answer. The name is visible, but the rest of the connection is encrypted. Kali's capture shows Kali's private address; the firewall swaps the source address (NAT) after the packet leaves this network.

![Wireshark: TLS Client Hello to archive.ubuntu.com](firewall-isolation-lab/p3-09-wireshark-tls.png)

## Snapshots

Snapshots named `isolation-tests-passed` on the firewall, Kali and `linux-target`, each with a description of the state it holds, so I can roll back if a later change breaks the isolation.
