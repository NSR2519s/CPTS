- Scanning performance plays a significant role when we need to scan an extensive network or are dealing with low network bandwidth.
- We can use various options to tell `Nmap` how fast (`-T <0-5>`), with which frequency (`--min-parallelism <number>`), which timeouts (`--max-rtt-timeout <time>`) the test packets should have, how many packets should be sent simultaneously (`--min-rate <number>`), and with the number of retries (`--max-retries <number>`) for the scanned ports the targets should be scanned.

### Timeouts

- When Nmap sends a packet, it takes some time (`Round-Trip-Time` - `RTT`) to receive a response from the scanned port.
- Generally, `Nmap` starts with a high timeout (`--min-RTT-timeout`) of 100ms.

#### Default Scan

```shell-session
sudo nmap 10.129.2.0/24 -F
```

#### Optimised RTT

```shell-session
sudo nmap 10.129.2.0/24 -F --initial-rtt-timeout 50ms --max-rtt-timeout 100ms
```

**Note** :- Setting the initial RTT timeout (`--initial-rtt-timeout`) to too short a time period may cause us to overlook hosts.

#### Max Retries

- Another way to increase scan speed is by specifying the retry rate of sent packets (`--max-retries`).
- The default value is `10`, but we can reduce it to `0`. This means if Nmap does not receive a response for a port, it won't send any more packets to that port and will skip it.

**E.g**:- 

**Default Scan** 

```shell-session
Kage2519@htb[/htb]$ sudo nmap 10.129.2.0/24 -F | grep "/tcp" | wc -l

23
```

**Reduced Retries**

```shell-session
Kage2519@htb[/htb]$ sudo nmap 10.129.2.0/24 -F --max-retries 0 | grep "/tcp" | wc -l

21
```

#### Rates

- When setting the minimum rate (`--min-rate <number>`) for sending packets, we tell `Nmap` to simultaneously send the specified number of packets. It will attempt to maintain the rate accordingly.
**Default Scan** 

```shell-session
Kage2519@htb[/htb]$ sudo nmap 10.129.2.0/24 -F -oN tnet.default

<SNIP>
Nmap done: 256 IP addresses (10 hosts up) scanned in 29.83 seconds
```

**Optimized Scan** 

```shell-session
Kage2519@htb[/htb]$ sudo nmap 10.129.2.0/24 -F -oN tnet.minrate300 --min-rate 300

<SNIP>
Nmap done: 256 IP addresses (10 hosts up) scanned in 8.67 seconds
```

#### Timing 
- Rate settings cannot always be optimized manually, like in a black-box penetration test.
- Thus NMAP offers 6 diffenret timing templates( -T<0-5>) for us to use.
- - `-T 0` / `-T paranoid`
- `-T 1` / `-T sneaky`
- `-T 2` / `-T polite`
- `-T 3` / `-T normal`
- `-T 4` / `-T aggressive`
- `-T 5` / `-T insane`