# Lab 01 | Isolated cybersecurity home lab

[Back to portfolio](../README.md) · Javier Mora · December 30, 2026

I built a two-machine lab in VMware Workstation on Windows 11 to practice network monitoring. Both machines received all four ICMP replies in each test. Neither had an IPv4 route to the external address I checked.

## 1. Network design

I placed both virtual machines on the same VMware LAN segment, `LAB-CYBER`. I removed the second, host-only adapter from Metasploitable 2 to eliminate its direct connection to the Windows host network.

```mermaid
flowchart LR
    K["Kali Linux · 192.168.100.10"] --- S["LAB-CYBER · 192.168.100.0/24"]
    S --- M["Metasploitable 2 · 192.168.100.20"]
```

| Machine | Role | Interface | IPv4 | Default gateway |
|---|---|---|---|---|
| Kali Linux | Analysis workstation | eth0 | 192.168.100.10/24 | None |
| Metasploitable 2 | Training system | eth0 | 192.168.100.20/24 | None |

<details>
<summary>VMware adapter settings for both machines</summary>

![Kali with one adapter on LAB-CYBER](screenshots/01-kali.webp)

![Metasploitable with the host-only adapter removed](screenshots/02-metasploitable.webp)

</details>

## 2. Static addressing

The segment had no DHCP server. On Kali, I activated a static NetworkManager profile and checked the address, connected route and active interface.

```bash
sudo nmcli connection up LAB-CYBER
ip -br addr
ip route
nmcli device status
```

![Kali address, route and active profile](screenshots/03-address.webp)

On Metasploitable 2, I replaced DHCP with a static configuration in `/etc/network/interfaces`. The Ethernet section was:

```text
auto eth0
iface eth0 inet static
    address 192.168.100.20
    netmask 255.255.255.0
    network 192.168.100.0
    broadcast 192.168.100.255
```

## 3. Troubleshooting an inactive interface

After a reboot, Metasploitable detected eth0 but showed no IPv4 address. Running `sudo ifup eth0` exposed a configuration error on line 2: `misplaced option`.

![ifup reports a configuration parsing error](screenshots/04-error.png)

I corrected the interface file and ran the following checks. The interface came up with the expected address and a connected route to the lab subnet.

```bash
sudo ifup eth0
ifconfig eth0
route -n
cat -n /etc/network/interfaces
```

![Active eth0 and corrected Ethernet configuration](screenshots/05-recovery.png)

## 4. Connectivity and isolation checks

| Source | Command | Replies | Packet loss | Mean RTT |
|---|---|---:|---:|---:|
| Kali | `ping -c 4 192.168.100.20` | 4/4 | 0% | 2.287 ms |
| Metasploitable 2 | `ping -c 4 192.168.100.10` | 4/4 | 0% | 3.072 ms |

On both machines, `ip route get 8.8.8.8` returned `Network is unreachable`. This local lookup checked the route to one external IPv4 address without sending packets. It did not test IPv6 or every possible path out of the lab.

![Kali ping and external route lookup](screenshots/06-kali-ping.webp)

![Metasploitable ping and external route lookup](screenshots/07-meta-ping.png)

## 5. Recovery snapshots

I saved a baseline for each VM before beginning packet analysis. I verified that both snapshots appeared in Snapshot Manager. I have not tested a restore as part of this exercise.

<details>
<summary>View both snapshot records</summary>

![01-Kali-Clean-Baseline](screenshots/08-kali-snapshot.webp)

![01-Metasploitable-Clean-Baseline](screenshots/09-meta-snapshot.webp)

</details>

## What I learned

The missing IPv4 address looked like a connectivity problem. The error from `ifup` showed that the system could not parse its configuration. Checking the interface, routing table and peer reachability separately helped me verify each layer of the fix.

For the next lab, I plan to capture the same ping exchange in Wireshark and compare ARP resolution with ICMP echo requests and replies.
