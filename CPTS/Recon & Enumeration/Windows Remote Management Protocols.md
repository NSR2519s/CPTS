- Remote management is **enabled by default** since Windows Server 2016.
- Built on **WS-Management protocol**(part of Windows hardware mgmt features).
- Capabilities:- 
		- Local & remote server hardware management.
		- Hardware diagnostics & BMC integration.
		- COM API & scripting objects(automation with WS-Management).

#### Main Components

1. **RDP**:- Remote Desktop Protocol
2. **WinRM**:- Windows Remote Management
3. **WMI**:- Windows Management Instrumentation

## Remote Desktop Protocol

#### Basics

- Developed by Microsoft for **remote GUI access** to Windows systems.
- Transmits **display+control** commands over IP(encrypted).
- Operates at **application Layer**(TCP/IP model).
- **Default ports**:- 
	- TCP/3389(main)
	- UDP/3389(admin/remote admin mode)
	- Installed by default on windows servers.

#### Network Requirements

###### Firewall Rules

- Must allow inbound 3389(both server & network firewall).

##### NAT setups

- Public IP address
- Port forwarding to server

#### Security Features

- **TLS/SSL**:- support since Vista -> encrypts session & login.
- Weaknesses:- 
	- Some systems still accept RDP Security (weak legacy encryption)
	- Default config: Only allow connections with **NLA(Network Level Authentication)**.


### Footprinting RDP

#### NMAP Enumeration

**Syntax**:- `nmap -sV -sC -p3389 --script rdp* <target>

* Reveals:- 
	* NLA enabled/disabled
	* Security layers supported: CredSSP,TLS,RDP Security
	* Host & domain names(NetBIOS,DNS)
	* Product version and OS details
	* System time
**Example output highlights**:

- NLA (CredSSP) supported.
- Product Version: Windows 10.0.17763.
- Hostname/domain info exposed.

#### Packet Tracing

**Syntax**:- `nmap -sV -sC -p3389 --packet-trace --disable-arp-ping -n <target>`

- Shows packet exchanges(handshakes, cookies).
- **Nmap RDP cookies**: `mstshash=nmap`
	- Can be detected by EDR/SOC.
	- May trigger defences & block tester.

#### Cisco `rdp-sec-check.pl`

A Perl script named [rdp-sec-check.pl](https://github.com/CiscoCXSecurity/rdp-sec-check) has also been developed by [Cisco CX Security Labs](https://github.com/CiscoCXSecurity) that can unauthentically identify the security settings of RDP servers based on the handshakes.

##### Installing and running rdp-sec-check.pl

```
git clone https://github.com/CiscoCXSecurity/rdp-sec-check.git && cd rdp-sec-check

./rdp-sec-check.pl <Target IP>
```


**Example findings**:

- **PROTOCOL_RDP**: not supported.
- **PROTOCOL_SSL**: not supported.
- **PROTOCOL_HYBRID (CredSSP/NLA)**: supported.
- Encryption methods tested: NONE, 40-bit, 56-bit, 128-bit, FIPS → **all unsupported**.
- Summary: only **Hybrid (NLA)** supported.

### Authentication & Connection

#### Methods

- Username/password (Most common). 
- Certificate-based/ smartcard auth(optional, rarely default).

#### Linux Clients
- xfreerdp, rdesktop, Remmina

##### Example connection:- 
`xfreerdp /u:username /p: "password" /v:<IP>`

##### Certificate warning behavior:

- Self-signed cert → “Certificate verification failure”.
- CN (Common Name) mismatch triggers error (e.g., hostname mismatch).
- Attack surface: user might ignore warnings → MITM risk.

### Pentester Notes

- **Nmap footprinting** = quick info dump (NLA, hostname, version).
- **Noise risk**: recognizable cookies (`mstshash=nmap`) betray scanning activity.
- **Weak configs**:
    - If server falls back to legacy RDP Security → brute-force/downgrade possible.
- **Cert weakness**: self-signed certs → MITM.
### Defender Notes – RDP Hardening

- Enforce **NLA**.
- Replace self-signed with **CA-signed certificates**.
- Limit RDP exposure:
    - Firewall rules (VPN-only).
    - Restrict to specific IPs.
- Disable RDP if unused.
- Use **MFA**.
- Monitor logs & detect scanning patterns (cookies, probe activity).

✅ **Quick Recap Mnemonic → “RDP SECURE”**

- **R**estrict to specific IPs.
- **D**isable if unused.
- **P**rotect with NLA.
- **S**igned certs (CA).
- **E**ncrypt with TLS.
- **C**ontrol brute-force (lockouts).
- **U**se MFA.
- **R**eview logs/detections.
- **E**xclude weak/legacy security layers.


## WinRM

- The Windows Remote Management (`WinRM`) is a simple Windows integrated remote management protocol based on the command line
- WinRM uses the Simple Object Access Protocol (`SOAP`) to establish connections to remote hosts and their applications.
- WinRM relies on `TCP` ports `5985` and `5986` for communication, with the last port `5986 using HTTPS`.
- Another component that fits WinRM for administration is Windows Remote Shell (`WinRS`), which lets us execute arbitrary commands on the remote system.
- It is enabled by default starting with the `Windows Server 2012` version.

### Core Features

- Manage Windows **remotely with PowerShell**:
    - Start/stop services.
    - Query event logs.
    - Execute commands.
    - Gather system info.
        
- Supports:
    - **Kerberos** (domain environment).
    - **NTLM** (workgroup).
    - **Certificate-based authentication**.

### Default Config

- Enabled by default on servers (2016+).
- Uses **listener** objects → accept HTTP/HTTPS traffic.
- WinRM service:
    - Runs under **Network Service** account.
    - Uses **HTTP.sys** for HTTP handling.

### Footpronting the Service

**Syntax**:- `nmap -sC -sV <Taregt IP> -p5985,5986 --disable-arp-ping -n `

- If we want to find out whether one or more remote servers can be reached via WinRM, we can easily do this with the help of PowerShell.
- The [Test-WsMan](https://docs.microsoft.com/en-us/powershell/module/microsoft.wsman.management/test-wsman?view=powershell-7.2) cmdlet is responsible for this, and the host's name in question is passed to it.
- In Linux-based environments, we can use the tool called [evil-winrm](https://github.com/Hackplayers/evil-winrm), another penetration testing tool designed to interact with WinRM.

##### Evil WinRM 

**Syntax**:- `evil-winrm -i <Target IP> -u <Username> -p <Password>`

### Pentester Notes

- If exposed (5985/5986):
    - Can brute-force domain/workgroup creds.
    - Lateral movement with stolen creds → **Pass-the-Hash (NTLM)**.
    
- Dangerous if **unencrypted HTTP (5985)** left open → credentials sniffable.

- Enumeration with tools:
    - **Nmap NSE** scripts.
    - `crackmapexec winrm` (CME).
    - Evil-WinRM (popular pentest tool).

### Defender Notes

- Use only **HTTPS (5986)** with trusted certificates.
- Restrict WinRM to **admin networks only**.
- Disable if not used.
- Monitor WinRM event logs:
    
    - Event ID 91 (service started).
    - Event ID 169 (connection).

## Windows Management Instrumentation (WMI)

- Windows Management Instrumentation (`WMI`) is Microsoft's implementation and also an extension of the Common Information Model (`CIM`), core functionality of the standardized Web-Based Enterprise Management (`WBEM`) for the Windows platform.
- WMI allows read and write access to almost all settings on Windows systems.
- Understandably, this makes it the most critical interface in the Windows environment for the administration and remote maintenance of Windows computers, regardless of whether they are PCs or servers.
- WMI is typically accessed via PowerShell, VBScript, or the Windows Management Instrumentation Console (`WMIC`). 
- WMI is not a single program but consists of several programs and various databases, also known as repositories.

### Footprinting the Service

- The initialization of the WMI communication always takes place on `TCP` port `135`, and after the successful establishment of the connection, the communication is moved to a random port.
- For example, the program [wmiexec.py](https://github.com/SecureAuthCorp/impacket/blob/master/examples/wmiexec.py) from the Impacket toolkit can be used for this.
#### WMIexec.py

**Syntax**:- 
```
/usr/share/doc/python3-impacket/examples/wmiexec.pyCry0l1t3:"P455w0rD!"@10.129.201.248 "hostname"
```

### Core Features

- Query OS info:

``` powershell

Get-WmiObject Win32_OperatingSystem

```

- Manage processes/services:- 

``` powershell

Get-WmiObject Win32_process

```

Remote capabilities (via RPC/DCOM):

- Requires **admin creds**.
- Often used by attackers for **lateral movement**.

### Pentester Notes

- Enumeration with **wmic** (CLI tool) or PowerShell:

``` powershell

wmic /node:<IP> /user:<user> /password:<pass> process list

```

- Can be abused to:
    - Run remote commands.
    - Harvest system info (users, shares, patches).
        
- Used in **living-off-the-land** attacks (stealthy).
- Malware often leverages WMI for **persistence** (event subscriptions).

### Defender Notes

- Restrict remote WMI to trusted hosts only.
- Monitor:
    - **Event ID 4688** (process creation).
    - **WMI persistence** → suspicious permanent event subscriptions.
- Use **firewall** to restrict DCOM (135) & RPC high ports.
- Enforce least privilege (WMI requires local admin by default).