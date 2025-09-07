sudo It is essential to understand how the tool we use works and how it performs and processes the different functions. We will only understand the results if we know what they mean and how they are obtained.

### What Info we need from NMAP

The information we need includes:

- Open ports and its services
- Service versions
- Information that the services provided
- Operating system

### Port Scan 

There are a total of 6 different states for a scanned port we can obtain:

|**State**|**Description**|
|---|---|
|`open`|This indicates that the connection to the scanned port has been established. These connections can be **TCP connections**, **UDP datagrams** as well as **SCTP associations**.|
|`closed`|When the port is shown as closed, the TCP protocol indicates that the packet we received back contains an `RST` flag. This scanning method can also be used to determine if our target is alive or not.|
|`filtered`|Nmap cannot correctly identify whether the scanned port is open or closed because either no response is returned from the target for the port or we get an error code from the target.|
|`unfiltered`|This state of a port only occurs during the **TCP-ACK** scan and means that the port is accessible, but it cannot be determined whether it is open or closed.|
|`open\|filtered`|If we do not get a response for a specific port, `Nmap` will set it to that state. This indicates that a firewall or packet filter may protect the port.|
|`closed\|filtered`|This state only occurs in the **IP ID idle** scans and indicates that it was impossible to determine if the scanned port is closed or filtered by a firewall.|

#### Discovering Open TCP Ports

1. By, default Nmap scans the top 1000 TCP ports with the SYN scan(**-sS**).
2.  SYN scan is set only to default when we run it as root because of the socket permissions required to create raw TCP packets. Otherwise, the TCP scan (**-sT**) is performed by default.
3. We can define the ports one by one(**-p 22,25,80,139,445**), by range(**-p 22-445**), by top ports (**--top-ports=10**) from the Nmap database that have been signed as most frequent, by scanning all ports(**-p-**).
4. We can also set a fast port scan, which contains top 100 ports (**-F**).

#### Nmap- Trace the Packets

```shell-session
Kage2519@htb[/htb]$ sudo nmap 10.129.2.28 -p 21 --packet-trace -Pn -n --disable-arp-ping
```

| **Scanning Options** | **Description**                      |
| -------------------- | ------------------------------------ |
| `10.129.2.28`        | Scans the specified target.          |
| `-p 21`              | Scans only the specified port.       |
| `--packet-trace`     | Shows all packets sent and received. |
| `-n`                 | Disables DNS resolution.             |
| `--disable-arp-ping` | Disables ARP ping.                   |
`RST` and `ACK` flags are used to acknowledge receipt of the TCP packet (`ACK`) and to end the TCP session (`RST`).

```shell-session
Starting Nmap 7.80 ( https://nmap.org ) at 2020-06-15 15:39 CEST
SENT (0.0429s) TCP 10.10.14.2:63090 > 10.129.2.28:21 S ttl=56 id=57322 iplen=44  seq=1699105818 win=1024 <mss 1460>
RCVD (0.0573s) TCP 10.129.2.28:21 > 10.10.14.2:63090 RA ttl=64 id=0 iplen=40  seq=0 win=0
Nmap scan report for 10.11.1.28
Host is up (0.014s latency).

PORT   STATE  SERVICE
21/tcp closed ftp
MAC Address: DE:AD:00:00:BE:EF (Intel Corporate)

Nmap done: 1 IP address (1 host up) scanned in 0.07 seconds
```

1. We can see from the SENT line that we (`10.10.14.2`) sent a TCP packet with the `SYN` flag (`S`) to our target (`10.129.2.28`).
2. In the next RCVD line, we can see that the target responds with a TCP packet containing the `RST` and `ACK` flags (`RA`).
3. `RST` and `ACK` flags are used to acknowledge receipt of the TCP packet (`ACK`) and to end the TCP session (`RST`).
#### Request

|**Message**|**Description**|
|---|---|
|`SENT (0.0429s)`|Indicates the SENT operation of Nmap, which sends a packet to the target.|
|`TCP`|Shows the protocol that is being used to interact with the target port.|
|`10.10.14.2:63090 >`|Represents our IPv4 address and the source port, which will be used by Nmap to send the packets.|
|`10.129.2.28:21`|Shows the target IPv4 address and the target port.|
|`S`|SYN flag of the sent TCP packet.|
|`ttl=56 id=57322 iplen=44 seq=1699105818 win=1024 mss 1460`|Additional TCP Header parameters.|
#### Response

| **Message**                        | **Description**                                                                   |
| ---------------------------------- | --------------------------------------------------------------------------------- |
| `RCVD (0.0573s)`                   | Indicates a received packet from the target.                                      |
| `TCP`                              | Shows the protocol that is being used.                                            |
| `10.129.2.28:21 >`                 | Represents targets IPv4 address and the source port, which will be used to reply. |
| `10.10.14.2:63090`                 | Shows our IPv4 address and the port that will be replied to.                      |
| `RA`                               | RST and ACK flags of the sent TCP packet.                                         |
| `ttl=64 id=0 iplen=40 seq=0 win=0` | Additional TCP Header parameters.                                                 |
#### Connect Scan
The Nmap TCP Connect Scan(-sT) uses the TCP three-way handshake to determine if a specific port on a target host is open or closed.

- The scan sends a `Syn` packet to the target port and waits for a response. 
- It is considered open if the target port responds with a `SYN-ACK` packet and closed if it responds with a `RST` packet.
- The `Connect` Scan also known as the full TCP connect scan is highly accurate because it completes the 3-way TCP handshake, allowing us to determine the exact state of a port(open,closed or filtered).
- However it is one of the least stealthy techniques easily detected by modern IDS/IPS solutions.
- It is useful when the target host has a personal firewall that drops incoming packets but allows outgoing packets.Connect scan can bypass the firewall and accurately determine the state of the target ports.

#### Discovering Open UDP Ports

```shell-session
Kage2519@htb[/htb]$ sudo nmap 10.129.2.28 -F -sU
```

|**Scanning Options**|**Description**|
|---|---|
|`10.129.2.28`|Scans the specified target.|
|`-F`|Scans top 100 ports.|
|`-sU`|Performs a UDP scan.|
```shell-session
Kage2519@htb[/htb]$ sudo nmap 10.129.2.28 -F -sU

Starting Nmap 7.80 ( https://nmap.org ) at 2020-06-15 16:01 CEST
Nmap scan report for 10.129.2.28
Host is up (0.059s latency).
Not shown: 95 closed ports
PORT     STATE         SERVICE
68/udp   open|filtered dhcpc
137/udp  open          netbios-ns
138/udp  open|filtered netbios-dgm
631/udp  open|filtered ipp
5353/udp open          zeroconf
MAC Address: DE:AD:00:00:BE:EF (Intel Corporate)

Nmap done: 1 IP address (1 host up) scanned in 98.07 seconds
```

```shell-session
Kage2519@htb[/htb]$ sudo nmap 10.129.2.28 -sU -Pn -n --disable-arp-ping --packet-trace -p 137 --reason 
```

|**Scanning Options**|**Description**|
|---|---|
|`10.129.2.28`|Scans the specified target.|
|`-sU`|Performs a UDP scan.|
|`-Pn`|Disables ICMP Echo requests.|
|`-n`|Disables DNS resolution.|
|`--disable-arp-ping`|Disables ARP ping.|
|`--packet-trace`|Shows all packets sent and received.|
|`-p 137`|Scans only the specified port.|
|`--reason`|Displays the reason a port is in a particular state.|
If we get an ICMP response with `error code 3` (port unreachable), we know that the port is indeed `closed`.

For all other ICMP responses, the scanned ports are marked as (`open|filtered`).

### CheatSheet

![[Network_Enumeration_With_Nmap_Module_Cheat_Sheet.pdf]]