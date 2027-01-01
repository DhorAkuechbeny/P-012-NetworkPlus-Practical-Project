# P-012 | Networking final project - Sharing files over a VPN

*Dhor Akuechbeny · BCIT Technology Support Professional · December 2026*

## Problem

I could ping Ubuntu Server from Windows 11 over OpenVPN, but I couldn't open the Samba share. Ubuntu Desktop could already read and edit files on that same share.

## Diagnosis

Windows had a tunnel address and a working route to the server. The TCP 445 test failed. When I checked pfSense, I saw that my SMB rule applied to connections from the client LAN. The Windows connection came in through OpenVPN.

![VirtualBox lab with Windows on the simulated WAN and two separate Ubuntu networks routed by pfSense](assets/topology.svg)

## Fix

I added a logged rule on the OpenVPN tab allowing TCP 445 from the Windows tunnel address to Ubuntu Server. I kept SMB closed on the WAN. On the server, I limited incoming SMB connections to the two lab clients with UFW.

## Verification

I opened `Demo.txt` on Windows, added a third line in Notepad and saved it. I then reopened the file from the share on Ubuntu Desktop. The third line was there.

| Check | What I saw |
| --- | --- |
| VPN client to the server | pfSense logged a pass on TCP 445 and a denial on TCP 80. |
| New anonymous Samba session | Samba returned `NT_STATUS_ACCESS_DENIED`. |
| Server firewall enabled | Both authorized clients could still open the shared file. |

[Read the case study](CASE_STUDY.md) · [See the addressing plan and Wireshark results](TESTS.md)

The addresses belong to my VirtualBox lab. The VPN profiles, raw capture and recordings are private.
