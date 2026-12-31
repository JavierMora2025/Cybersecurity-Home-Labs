# Lab 02 | Wireshark traffic analysis

[Back to the portfolio](../README.md) · Javier Mora · December 31, 2026

**Why did ARP account for 96.1% of a capture from a four-ping test?** I separated traffic from the test, repeated address lookups and background service announcements. All four pings succeeded. The unresolved address was a different IP on the same subnet.

## Capture and scope

I captured traffic on Kali Linux (`eth0`, 192.168.100.10/24) while pinging Metasploitable 2 (192.168.100.20/24) on the isolated VMware LAN segment LAB-CYBER. I used Wireshark 4.6.9, Linux networking tools and capinfos.

The original file, `Lab02-ARP-ICMP-Traffic.pcapng`, stayed in the lab. This report uses the saved screenshots of packet details, statistics and filter counts. It does not include a raw packet capture or an independent verification of the file digest.

| Traffic | Frames | Share |
|---|---:|---:|
| ARP requests for 192.168.100.1 | 243 | 95.3% |
| ARP request and reply for 192.168.100.20 | 2 | 0.8% |
| ICMP echo requests and replies | 8 | 3.1% |
| UDP browser announcements | 2 | 0.8% |
| **Total** | **255** | **100%** |

The capture spans 247.808 seconds and contains 11,635 bytes of frame data. Wireshark reported zero dropped packets. The two ARP rows together account for 245 frames. The UDP, NetBIOS, SMB and Browser rows in Protocol Hierarchy describe the same two frames at different layers.

![Protocol hierarchy with 245 ARP frames and 10 IPv4 frames](screenshots/06-hierarchy.webp)

## 1. Verify the controlled exchange

I ran `ping -c 4 192.168.100.20` from Kali. Frame 58 asked for the MAC address of .20. Frame 59 supplied `00:0c:29:fa:dd:2a` about 0.812 ms later. The reply included 18 bytes of Ethernet padding. The request and reply measured 42 and 60 captured bytes respectively.

| Sequence | Request | Reply | Time between frames |
|---:|---:|---:|---:|
| 1 | 60 | 61 | 0.422 ms |
| 2 | 63 | 64 | 0.741 ms |
| 3 | 66 | 67 | 2.599 ms |
| 4 | 69 | 70 | 2.385 ms |

The eight ICMP frames shared identifier `0xa1a3` and totaled 784 bytes. Matching the identifier, sequence and reversed addresses confirmed four complete pairs. The mean interval between captured requests and replies was 1.537 ms. The ping utility reported 1.778 ms at the application level.

## 2. Investigate repeated ARP requests

**Disposition · Unanswered address resolution confirmed. Trigger unknown.**

Kali sent 243 requests for 192.168.100.1 at roughly one-second intervals. No ARP replies from that address appeared in the capture. The neighbor table showed INCOMPLETE for .1. The active profile showed no IPv4 gateway or configured DNS server. The connected /24 route puts .1 on the local segment, so Kali can attempt address resolution without a default gateway.

![Filter count for ARP requests targeting .1](screenshots/12-requests.webp)

I would check the active resolver and local processes during a recurrence before changing any settings. The evidence does not identify the initiating process or establish malicious activity.

## 3. Identify background broadcasts

**Disposition · Consistent with local service announcements.**

Metasploitable sent two broadcasts to 192.168.100.255, totaling 543 bytes. Frame 223 (286 bytes) was a Local Master Announcement. Frame 224 (257 bytes) was a Domain/Workgroup Announcement. Frame 223 used UDP port 138 in both directions and named WORKGROUP, METASPLOITABLE and the browser mailslot. The advertised host comment mentioned Samba 3.0.20-Debian. That string alone cannot verify the installed version.

![Browser command, NetBIOS group and SMB mailslot in frame 223](screenshots/16-browser.webp)

The eight-minute update period is an advertised field. The capture lasted less than five minutes, so it cannot establish that recurrence interval.

[Protocol reference · Microsoft MS-BRWS, LocalMasterAnnouncement](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-brws/bad3829d-a8e9-4a85-aa21-81d50867a77f)

## Reproduce the counts in Wireshark

Apply one display filter at a time to the original capture.

| Display filter | Expected count |
|---|---:|
| `arp.opcode == 1 && arp.dst.proto_ipv4 == 192.168.100.1` | 243 |
| `arp.opcode == 2 && arp.src.proto_ipv4 == 192.168.100.1` | 0 |
| `arp && (arp.src.proto_ipv4 == 192.168.100.20 or arp.dst.proto_ipv4 == 192.168.100.20)` | 2 |
| `icmp && ip.addr == 192.168.100.20` | 8 |
| `udp && ip.dst == 192.168.100.255` | 2 |

## Evidence index

1. [Ping and neighbor table](screenshots/01-ping.webp)
2. [ARP request](screenshots/02-arp-request.webp)
3. [ARP reply](screenshots/03-arp-reply.webp)
4. [ICMP request](screenshots/04-echo-request.webp)
5. [ICMP reply](screenshots/05-echo-reply.webp)
6. [Protocol hierarchy](screenshots/06-hierarchy.webp)
7. [Ethernet conversations](screenshots/07-ethernet-conversations.webp)
8. [Ethernet endpoints](screenshots/08-ethernet-endpoints.webp)
9. [IPv4 endpoints](screenshots/09-ipv4-endpoints.webp)
10. [IPv4 conversations](screenshots/10-ipv4-conversations.webp)
11. [Capture metadata](screenshots/11-capinfos.webp)
12. [Requests for .1](screenshots/12-requests.webp)
13. [Zero replies from .1](screenshots/13-replies.webp)
14. [Kali routes and network profile](screenshots/14-kali-network.webp)
15. [UDP header](screenshots/15-udp.webp)
16. [NetBIOS and SMB browser fields](screenshots/16-browser.webp)
17. [Advertised host details](screenshots/17-announcement.webp)
