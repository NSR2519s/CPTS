
### Host Discovery

1. The most effective host discovery method is to use **ICMP echo requests.**
2. **Scan the Network Range first** 
```shell-session
sudo nmap 10.129.2.0/24 -sn -oA tnet
```

		- 10.129.2.0/24 - Network Range
		- -sn - disables port scan
		- -oA - Stores the results in all formats starting with the name 'tnet'.

3. Scan IP List - If we have a list of hosts in a .txt file we can feed that to NMAP as well. Eg. 
```shell-session
sudo nmap -sn -oA tnet -iL hosts.lst
```
	
`-sn`- Disables port scanning.
`-oA tnet` -Stores the results in all formats starting with the name 'tnet'.
`-iL` - Performs defined scans against targets in provided 'hosts.lst' list.
4. Scan Multiple IPs
```shell-session
sudo nmap -sn -oA tnet 10.129.2.18 10.129.2.19 10.129.2.20
```

5. Scan Single IP 
```shell-session
sudo nmap 10.129.2.18 -sn -oA host
```

	**Note** -  1. If we disable port scan (`-sn`), Nmap automatically ping scan with `ICMP Echo Requests` (`-PE`)
				2. Once such a request is sent, we usually expect an `ICMP reply` if the pinging host is alive.

 5.  Nmap by default does not need an ICMP ping to determine if a host is alive. As an ARP reply to an ARP ping can also tell if any host is active/present or not.
			 1. To ensure that ICMP echo requests are sent, we also define the option (`-PE`) for this.
			```shell-session
			Kage2519@htb[/htb]$ sudo nmap 10.129.2.18 -sn -oA host -PE --packet-trace 
			``` - -- packet-trace - shows all packets sent and received
			- -PE Performs the ping scan by using 'ICMP Echo requests' against the target
			1. Another way to determine why Nmap has our target marked as "alive" is with the "`--reason`" option.
				```shell-session
				sudo nmap 10.129.2.18 -sn -oA host -PE --reason 
				```
				We see here that `Nmap` does indeed detect whether the host is alive or not through the `ARP request` and `ARP reply` alone.
				
				2. To disable ARP requests and scan our target with the desired `ICMP echo requests`, we can disable ARP pings by setting the "`--disable-arp-ping`" option.
				```shell-session
				Kage2519@htb[/htb]$ sudo nmap 10.129.2.18 -sn                  -oA host -PE --packet-trace --disable-arp-     ping 
				```
6. More strategies about host discovery can be found at:
[https://nmap.org/book/host-discovery-strategies.html](https://nmap.org/book/host-discovery-strategies.html)