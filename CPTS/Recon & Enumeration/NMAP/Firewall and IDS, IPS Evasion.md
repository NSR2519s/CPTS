- Nmap gives us many different ways to bypass firewalls rules and IDS/IPS. Eg: Fragmentation of packets, use of decoys etc.

#### Firewalls

- A firewall is a security measure against unauthorized connection attempts from external networks.
- Every firewall security system is based on a software component that monitors network traffic between the firewall and incoming data connections and decides how to handle the connection based on the rules that have been set.
- It checks whether individual network packets are being passed, ignored, or blocked. This mechanism is designed to prevent unwanted connections that could be potentially dangerous.

#### IDS/IPS

- Like the firewall, the intrusion detection system (`IDS`) and intrusion prevention system (`IPS`) are also software-based components.
- `IDS` scans the network for potential attacks, analyzes them, and reports any detected attacks.
- `IPS` complements `IDS` by taking specific defensive measures if a potential attack should have been detected.
- The analysis of such attacks is based on pattern matching and signatures.
- If specific patterns are detected, such as a service detection scan, `IPS` may prevent the pending connection attempts.

### Determine Firewalls & Their Rules

- When a port is shown as filtered, it can have several reasons.
- The packets can either be `dropped`, or `rejected`.
- The `dropped` packets are ignored, and no response is returned from the host.
- This is different for `rejected` packets that are returned with an `RST` flag.
	- These packets contain different types of ICMP error codes or contain nothing at all.
	- Such errors can be:

		- Net Unreachable
		- Net Prohibited
		- Host Unreachable
		- Host Prohibited
		- Port Unreachable
		- Proto Unreachable
- Nmap's ==TCP ACK scan (`-sA`) method is much harder to filter== for firewalls and IDS/IPS systems than regular SYN (`-sS`) or Connect scans (`sT`) because they only send a TCP packet with only the `ACK` flag.
- When a port is closed or open, the host must respond with an `RST` flag.
- Most connection attempts (with the `SYN` flag) from external networks are usually blocked by firewalls.
- However, the packets with the `ACK` flag are often passed by the firewall because the firewall cannot determine whether the connection was first established from the external network or the internal network.
  
  ### Detect IDS/IPS

- Unlike firewalls and their rules, the detection of IDS/IPS systems is much more difficult because these are passive traffic monitoring systems.
- `IDS systems` examine all connections between hosts. If the IDS finds packets containing the defined contents or specifications, the administrator is notified and takes appropriate action in the worst case.
- `IPS systems` take measures configured by the administrator independently to prevent potential attacks automatically. It is essential to know that IDS and IPS are different applications and that IPS serves as a complement to IDS.
- Several virtual private servers (`VPS`) with different IP addresses are recommended to determine whether such systems are on the target network during a penetration test.
1. `IDS systems` alone are usually there to help administrators detect potential attacks on their network. They can then decide how to handle such connections. We can trigger certain security measures from an administrator, for example, by aggressively scanning a single port and its service. Based on ==whether specific security measures are taken, we can detect if the network has some monitoring applications or not.==
2. One method to determine whether such `IPS system` is present in the target network is to scan from a single host (`VPS`). ==If at any time this host is blocked and has no access to the target network, we know that the administrator has taken some security measures.== Accordingly, we can continue our penetration test with another `VPS`.
3. Consequently, we know that we need to be quieter with our scans and, in the best case, disguise all interactions with the target network and its services.

#### Decoys
- With the Decoy(-D) method, Nmap generates various random IP addresses inserted into the IP header to disguise the origin of the packet sent.
- With this method, we can generate random (`RND`) a specific number (for example: `5`) of IP addresses separated by a colon (`:`).

#### Testing Firewall Rule

```shell-session
Kage2519@htb[/htb]$ sudo nmap 10.129.2.28 -n -Pn -p445 -O

Starting Nmap 7.80 ( https://nmap.org ) at 2020-06-22 01:23 CEST
Nmap scan report for 10.129.2.28
Host is up (0.032s latency).

PORT    STATE    SERVICE
445/tcp filtered microsoft-ds
MAC Address: DE:AD:00:00:BE:EF (Intel Corporate)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 3.14 seconds
```

- We test the port 445(SMB Service) on IP 10.129.2.28 and find out that the port is filtered and is directly dropping out packets.
  
  **Now we try the same scan using a different IP**
```shell-session
Kage2519@htb[/htb]$ sudo nmap 10.129.2.28 -n -Pn -p 445 -O -S 10.129.2.200 -e tun0

Starting Nmap 7.80 ( https://nmap.org ) at 2020-06-22 01:16 CEST
Nmap scan report for 10.129.2.28
Host is up (0.010s latency).

PORT    STATE SERVICE
445/tcp open  microsoft-ds
MAC Address: DE:AD:00:00:BE:EF (Intel Corporate)
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Linux 2.6.32 - 2.6.35 (94%), Linux 2.6.32 - 3.5 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop

OS detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 4.11 seconds
```

- Here we see that this spoofed ip was not blocked hence the Firewall is blocking that specific IP.

#### DNS Proxying

If a network or a company is using DMZs or DNS servers it might be smart to use the DNS server's IP for sending requests as the firewalls and servers would trust a company's DNS servers more than an external IP.

We can use `TCP port 53` as a source port (`--source-port`) for our scans. If the administrator uses the firewall to control this port and does not filter IDS/IPS properly, our TCP packets will be trusted and passed through.