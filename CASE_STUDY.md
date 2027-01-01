# Why Windows could ping the server but couldn't open the share

[Project overview](README.md) · [Test results](TESTS.md)

I wanted to see whether I could work on the same file from two places. One client was on a local network and the other was outside it, connected through a VPN. I also wanted to check what would happen if someone reached the share without signing in.

## Getting the desktop online

I used a VirtualBox NAT Network for the lab WAN and two Internal Networks for the client and server. Ubuntu Desktop got a DHCP lease from pfSense. It could reach `1.1.1.1`, but the DNS resolver on pfSense returned `REFUSED` when I queried a name.

That reply gave me somewhere to start. I checked the resolver access policy for the client LAN and corrected it. Ubuntu then received a DNS answer from the gateway and all four pings to `google.ca` came back.

The server had a different problem. I allowed it to query its gateway for DNS and reach the Ubuntu package repositories. APT could now get the package information, but it said the metadata was **not yet valid**. The server clock was behind. Once I corrected the UTC time, the update went through.

## Testing the firewall before opening the share

I gave Ubuntu Server a static address and set its gateway to the pfSense interface on the server LAN. That gave it a route back to both the desktop and the VPN client.

I put an ICMP exception for the desktop above a logged block between the two LANs. The block sat above the general internet rule. I could ping the server, but my first TCP 445 test timed out. I found three blocked SYN packets in the pfSense log. At this point that was the result I wanted.

I added a TCP 445 exception for the desktop and server above the block. I left the WAN closed to SMB.

## Checking who could use the share

I set up `BCITShare` with a dedicated non-login account and made that account the owner of the directory. I used mode `0700`, disabled guest access and limited the share to the Samba account. I checked the configuration with `testparm -s`, reloaded the service and confirmed that `smbd` was active.

From Ubuntu Desktop, I created a folder named `SMB-Test`. I checked the owner on the server, copied in `Demo.txt` and saved a second line. Since the file manager was already signed in, I opened a separate anonymous session for the next check.

```bash
smbclient //192.168.120.10/BCITShare -U '%' -N -c 'ls'
```

Samba denied the connection to the share. This was different from the earlier timeout. This time I got an answer from the service itself.

## Following the Windows connection

My first VPN test used the desktop as the internal target. I could reach it with the tunnel up and lost access when I disconnected. After adding the server network, I changed the advertised route to the server's single address, `192.168.120.10/32`, updated the ICMP rule and reconnected Windows.

I could ping the server. TCP 445 still failed. The earlier exception applied to traffic arriving from the **client LAN**. Windows was arriving through **OpenVPN**.

I added a logged rule on the OpenVPN tab for TCP 445 from `10.76.130.2` to `192.168.120.10`. I tested again from the same tunnel address. The port check passed and the log showed a separate attempt to TCP 80 being denied.

I opened `\\192.168.120.10\BCITShare\SMB-Test` in File Explorer and signed in. Both lines were there. I added the third line from Windows and verified it from Ubuntu. That last check mattered to me because opening a file only tells me I can read it.

## One more check on the server

I enabled UFW with the two specific IPv4 allowances for SMB above the rules denying other IPv4 and IPv6 connections to TCP 445. I opened the file again on both clients. Both still worked.

If I repeated this lab, I'd reconnect the VPN and check the assigned address before testing the share again. The firewall rules I used referenced the address from that particular session. A different lease would change what those rules matched.

[See the addressing plan, Wireshark observations and test results](TESTS.md)
