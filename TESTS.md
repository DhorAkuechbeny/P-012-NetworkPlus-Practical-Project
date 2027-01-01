# Networking lab | Test record

[Overview](README.md) · [Case study](CASE_STUDY.md)

I recorded these results in my December 2026 lab report. The page numbers refer to that private report.

## Addressing plan

| Segment | Network | Addresses used in the test |
| --- | --- | --- |
| Lab WAN | `172.30.210.0/24` | VirtualBox NAT gateway .1, pfSense em0 .3, Windows .4 |
| Client LAN | `192.168.110.0/24` | pfSense em1 .1, DHCP pool .100 to .149, Ubuntu Desktop .100 |
| Server LAN | `192.168.120.0/24` | pfSense em2 .1, Ubuntu Server .10 static |
| OpenVPN | `10.76.130.0/24` | Windows .2 during the recorded session |

The WAN and tunnel addresses belong to the same Windows VM. The IP addresses ending in .1 on the two internal networks are separate interfaces on pfSense.

## From the first ping to the final edit

| Test | What I observed | Pages |
| --- | --- | --- |
| Client internet access | A public IP responded while DNS returned `REFUSED`. After the resolver change, I got a DNS answer and four replies from `google.ca`. | 3-4, 12 |
| Windows to pfSense WAN | No echo replies. The VPN connection on UDP 1194 still worked. | 5-6 |
| First VPN route | Windows reached the desktop while connected and lost access on disconnect. | 5-6 |
| Client LAN to server | Ping passed. Three TCP 445 SYN packets hit the block before I added the SMB rule. | 7-8 |
| Authenticated desktop | The directory appeared on the server. I edited the shared file from Ubuntu. | 9 |
| Anonymous client | The share rejected a new session with `NT_STATUS_ACCESS_DENIED`. | 9 |
| Windows to server over VPN | Ping passed before TCP 445 did. After the rule change, the firewall logged a 445 pass and a separate TCP 80 deny. | 10 |
| Windows write, Ubuntu read | Ubuntu displayed the third line saved from Windows. | 13 |
| Server firewall enabled | Both clients could still open the file after I applied UFW rules. | 14 |

## What the capture showed

I captured on Windows Ethernet and used this Wireshark display filter.

```text
udp.port == 1194 && ip.addr == 172.30.210.3
```

My notes record **97 matching packets**, including **70 OpenVPN data packets**. Frames 174 and 175 showed the start of the handshake. The last matching pair, 818 and 819, showed a client control packet and a server acknowledgement. I checked OpenVPN Connect separately for the disconnected state.

Wireshark flagged some packets as malformed. I didn't establish why. I checked the assigned tunnel address and the internal connection alongside the capture. For the file contents, I relied on what I could read back from the share.

## What I would measure separately

I configured outbound NAT on pfSense. The desktop's internet test covered the whole path, including VirtualBox NAT. To show exactly where the source address changed, I'd compare the same connection on the pfSense LAN and WAN interfaces. I didn't record that comparison in this lab.
