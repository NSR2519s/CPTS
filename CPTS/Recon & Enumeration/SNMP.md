### Basics

- `Simple Network Management Protocol` ([SNMP](https://datatracker.ietf.org/doc/html/rfc1157)) was created to monitor network devices.
- In addition, this protocol can also be used to handle configuration tasks and change settings remotely.
- SNMP-enabled hardware includes routers, switches, servers, IoT devices, and many other devices that can also be queried and controlled using this standard protocol.
- The current version is `SNMPv3`, which increases the security of SNMP.
- SNMP transmits control commands using agents over UDP port `161`.
- While in classical communication, it is always the client who actively requests information from the server.
- SNMP also enables the use of so-called `traps` over UDP port `162`. These are data packets sent from the SNMP server to the client without being explicitly requested.


SNMP is basically:

- **A language** for network devices to share status/configuration.
    
- Uses **UDP 161** for requests/responses and **UDP 162** for traps.
    
- Devices speak SNMP through an **agent**; clients are called **managers**.
    

Here are some key building blocks from what you pasted:

|Term|Plain-English Meaning|HTB Relevance|
|---|---|---|
|**MIB**|Dictionary of what you can ask a device, in a tree structure.|Helps you know _what_ data to query.|
|**OID**|A numeric “address” for a specific item in the MIB.|If you find the right OID, you might dump user accounts, configs, etc.|
|**Community String**|Like a password to read/write data. Defaults often set to `public` or `private`.|Bruteforcing or sniffing these can give you access.|
|**Trap**|An alert the device sends automatically when something happens.|Sometimes reveals info passively without scanning.|

---

#### Security Implications

SNMP’s versions tell you where the weak points are:

- **v1** → No authentication, no encryption, everything plaintext.
    
- **v2c** → Still plaintext community strings; slightly more features.
    
- **v3** → Adds authentication & encryption (but many devices still misconfigured).
    

💡 **Takeaway:** v1 & v2c are gold mines for pentesters because if you can sniff traffic or guess the community string, you might control or dump info from the device.

---

#### Pentesting Mindset for SNMP

When attacking SNMP , the typical workflow is:

1. **Enumerate** — Use `nmap -sU -p 161 --script snmp* <target>` or `snmpwalk` to query with a guessed/default string (`public`).
    
2. **Bruteforce Community Strings** — Tools like `onesixtyone` to find a working string.
    
3. **Dump Sensitive Info** — Running `snmpwalk` with the string and browsing OIDs for users, network interfaces, running processes, etc.
    
4. **Look for Leverage** — SNMP “write” access could mean changing configs, routing tables, or rebooting the device.

### Default Configuration


The basic settings for the SNMP service includes IP addresses, ports,MIB,OIDs,authentication and community strings.

#### SNMP Daemon Config

**Syntax**:- `cat /etc/snmp/snmpd.conf | grep -v "#" | sed -r '/^\s*$/d'`

```shell-session
sysLocation    Sitting on the Dock of the Bay
sysContact     Me <me@example.org>
sysServices    72
master  agentx
agentaddress  127.0.0.1,[::1]
view   systemonly  included   .1.3.6.1.2.1.1
view   systemonly  included   .1.3.6.1.2.1.25.1
rocommunity  public default -V systemonly
rocommunity6 public default -V systemonly
rouser authPrivUser authpriv -V systemonly
```

### Dangerous Settings

Some dangerous settings that the administrator can make with SNMP are:

|**Settings**|**Description**|
|---|---|
|`rwuser noauth`|Provides access to the full OID tree without authentication.|
|`rwcommunity <community string> <IPv4 address>`|Provides access to the full OID tree regardless of where the requests were sent from.|
|`rwcommunity6 <community string> <IPv6 address>`|Same access as with `rwcommunity` with the difference of using IPv6.|
### Footprinting the Service

- Footprinting tools:- 
  
  1. `NMAP`- to enumerate the service
  2. `snmpwalk` - used to query the OIDs with their information
  3. `onesixtyone` - used to brute-force the names of the community strings since they can be named arbitrarily by the administrator
  4. `braa` 


#### NMAP

**Syntax**:- `nmap -sU -p 161 --script snmp* <target>`
#### SNMPwalk

**Syntax**:- `snmpwalk -v2c -c public <Target IP>`

- Once we know the community string and the SNMP service that does not require authentication (versions 1, 2c), we can query internal system information like this.
- If we do not know the community string, we can use `onesixtyone` and `SecLists` wordlists to identify these community strings.

#### OneSixtyOne

```
sudo apt install onesixtyone

onesixtyone -c /usr/share/seclists/Discovery/SNMP/snmp.txt <Target IP>
```

**Note**:- Often when enumerating a network with over 100 different servers managed using SNMP, the labels, in that case, will have some pattern to them.

Therefore, we can use different rules to guess them. We can use the tool [crunch](https://secf00tprint.github.io/blog/passwords/crunch/advanced/en) to create custom wordlists.

#### Braa

**Syntax**:- ```
```sudo apt install braa
   braa <comunity string>@<IP>:.1.3.6.*  # Syntax
   braa public@<Target IP>:.1.3.6.*
```