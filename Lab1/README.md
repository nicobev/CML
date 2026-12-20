# Lab 1: Basic Connectivity (Cisco Modeling Labs)
My personal homelab for CompTIA Network+ study. Built and tested in Cisco Modeling Labs (CML).

## Goal
Connect two hosts through a switch on one subnet, then watch how ARP and ICMP work at the packet level. Breaking the network on purpose in two different ways and diagnosing each failure based on evidence.

## Topology
![Topology](screenshots/topology.png)
| Link | Device A | Device B |
| :-- | :--: | --: |
| 1 | H1 eth0 | SW1 GigabitEthernet0/1 | 
| 2 | H2 eth0 | SW1 GigabitEthernet0/2 | 

Nodes:
- 1 x IOSvL2 (SW1, unconfigured, acts as a plain Layer 2 switch),
- 2 x Alpine Linux (H1, H2).

## Addressing
| Device | Interface | IP | Mask | MAC |
| :-- | :--: | :--: | :--: | --: |
| H1 | eth0 | 192.168.10.11 | 255.255.255.0 (/24) | 52:54:00:bf:8f:dd |
| H2 | eth0 | 192.168.10.12 | 255.255.255.0 (/24) | 52:54:00:06:28:f1 |

No gateway is configured. All traffic stays inside 192.168.10.0/24.

## Configuration
On each host; the console is a normal user so `sudo` is required.

H1:
```
ip addr add 192.168.10.11/24 dev eth0
ip link set eth0 up
ip addr show eth0
```

H2:
```
ip addr add 192.168.10.12/24 dev eth0
ip link set eth0 up
ip addr show eth0
```

## Testing
```
ip neigh
ping -c 2 192.168.10.12
ip neigh
```

## Packet Capture
Commands ran on H1: `ping -c 2 192.168.10.12` then `ip neigh`.

Result: 0% packet loss. H1's neighbor table shows `192.168.10.12 lladdr 52:54:00:06:28:f1 REACHABLE`. SW1's `show mac address-table` shows H1 on Gi0/1 and H2 on Gi0/2.

Capture on the H1-SW1 link, filtered with `arp || icmp`:
![Baseline Capture](screenshots/baseline-filtered.png)

| Packet | What it is |
|---|---|
| ARP request | H1 broadcasts "who has 192.168.10.12?" to ff:ff:ff:ff:ff:ff |
| ARP reply | H2 answers H1 directly with its MAC |
| ICMP echo request | H1 to H2, TTL 64 |
| ICMP echo reply | H2 to H1, TTL 64 |
 
The second ping needs no ARP because H1 already cached H2's MAC. The captured TTL is 64 because no router is between the hosts, so it is not decremented.

## Failure A: no host owns the IP (ARP fails)

Change made: H2's address was changed from 192.168.10.12.
 
Test: `ping -c 2 192.168.10.12` from H1 gave 100% packet loss.
 
Evidence from H1: `ip neigh` showed `192.168.10.12 dev eth0 FAILED` (no MAC learned).
 
Capture: H1 sent three ARP requests for 192.168.10.12, about a second apart, with no reply. No ICMP packets were sent at all.
 
![Failure A capture](screenshots/failure-arp-filtered.png)
 
Diagnosis: 192.168.10.12 is in H1's own subnet, so H1 ARPs for it directly. No device had that address, so nobody answered. The ping failed at the ARP step, before ICMP.

## Failure B: no route to the subnet

Change made: H2 was set to 192.168.20.12/24 (a different subnet from H1).
 
Test: `ping 192.168.20.12` from H1 returned `ping: sendto: Network unreachable` immediately.
 
Diagnosis: H1's routing table only has 192.168.10.0/24. With no route to 192.168.20.0/24 and no default gateway, H1 never sent a packet. There is nothing to capture for this case, since nothing left H1.

## Comparison
| Test | Result | Where it fails |
|---|---|---|
| Ping 192.168.10.12 (nobody owns it) | 100% loss, ARP `FAILED` | Same subnet, ARP gets no reply |
| Ping 192.168.20.12 (different subnet) | `Network unreachable` | No route, nothing is sent |
 
Layer 2 was fine in both cases (same switch, same VLAN). Two hosts on the same switch still cannot communicate across subnets without a router.

## Restoring H2
H2 was set back to 192.168.10.12/24.
 
Commands from H1: `ping -c 2 192.168.10.12` returned 0% loss, and `ip neigh` showed `192.168.10.12 lladdr 52:54:00:06:28:f1 REACHABLE`.
 
![After capture](screenshots/after-filtered.png)
 
The capture shows the same sequence as the baseline: ARP request, ARP reply, then two echo request/reply pairs.
 
## Unfiltered Capture
![Unfiltered capture](screenshots/unfiltered.png)
 
| Traffic | Source | Explanation |
|---|---|---|
| STP BPDUs every 2 s | SW1 | Spanning tree runs by default on the switch |
| CDP / DTP | SW1 | Cisco discovery and trunk negotiation. The device ID shows the default `inserthostname-here` |
| DHCP Discover (UDP 68 to 67, 0.0.0.0 to 255.255.255.255) | H1, H2 | The hosts try DHCP and no server answers |
| IPv6 router solicitation | H1 | No IPv6 router present |

## Troubleshooting Method Used
1. Identify the problem: ping fails.
2. Establish a theory: the destination is not answering ARP, or there is no route.
3. Test the theory: check `ip neigh`, `ip route`, the switch MAC table, and a capture.
4. Plan and implement the fix: restore H2's address.
5. Verify: ping succeeds, neighbor entry is `REACHABLE`, new capture matches the baseline.
6. Document: this file.

## Learned
- ARP maps an IP address to a MAC address on the local subnet. A host must resolve it before it can send the frame.
- A switch learns MAC addresses from the frames it sees. Its table matches what ARP learned.
- "100% loss" and "network unreachable" are different problems. One means the destination is not answering, the other means the sender has nowhere to send the packet.
- Hosts on different subnets need a router even when they share a switch.
- Most of what is on the wire is background protocols (STP, CDP, DHCP). Capture filters make the real conversation visible.
