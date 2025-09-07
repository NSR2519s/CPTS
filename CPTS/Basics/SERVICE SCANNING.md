
## NMAP

- Suppose that we want to perform a basic scan against a target residing at 10.129.42.253. To do this we should type `nmap 10.129.42.253` and hit return. This scans only the 1000 most common ports. NMAP wil by default conduct a TCP scan unless specifically requested to perform a UDP scan.
- We can locate nmap scripts using the following command
```shell-session
Kage2519@htb[/htb]$ locate scripts/citrix

/usr/share/nmap/scripts/citrix-brute-xml.nse
/usr/share/nmap/scripts/citrix-enum-apps-xml.nse
/usr/share/nmap/scripts/citrix-enum-apps.nse
/usr/share/nmap/scripts/citrix-enum-servers-xml.nse
/usr/share/nmap/scripts/citrix-enum-servers.nse
```

- Post locating scripts we can run a script scan as follows: 
```
nmap --script <script name> -p <port> <host>
```
### Banner Grabbing with NMAP

- Banner grabbing is a useful technique to fingerprint a service quickly.
- Nmap will attempt to grab the banners if the syntax `nmap -sV --script=banner <target>` is specified.
- ```shell-session
Kage2519@htb[/htb]$ nc -nv 10.129.42.253 21

(UNKNOWN) [10.129.42.253] 21 (ftp) open
220 (vsFTPd 3.0.3)

## FTP

- Check for anonymous logins
- Read the details of NMAP script to gain more info about FTP configurations

## SMB

- SMB (Server Message Block) is a prevalent protocol on Windows machines that provides many vectors for vertical and lateral movement.
- `Nmap` has many scripts for enumerating SMB, such as [smb-os-discovery.nse](https://nmap.org/nsedoc/scripts/smb-os-discovery.html), which will interact with the SMB service to extract the reported operating system version.
```shell-session
Kage2519@htb[/htb]$ nmap --script smb-os-discovery.nse -p445 10.10.10.40
```

## Shares

SMB allows users and administrators to share folders and make them accessible remotely by other users.

A tool that can enumerate and interact with SMB shares is [smbclient](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html).

The `-L` flag specifies that we want to retrieve a list of available shares on the remote host, while `-N` suppresses the password prompt.

```shell-session
Kage2519@htb[/htb]$ smbclient -N -L \\\\10.129.42.253

	Sharename       Type      Comment
	---------       ----      -------
	print$          Disk      Printer Drivers
	users           Disk      
	IPC$            IPC       IPC Service (gs-svcscan server (Samba, Ubuntu))
SMB1 disabled -- no workgroup available
```

To gain access to a specific share using a specific user's password we can use the following command:- 

```shell-session
Kage2519@htb[/htb]$ smbclient -U bob \\\\10.129.42.253\\users
```

## SNMP

SNMP Community strings provide information and statistics about a router or device, helping us gain access to it. The manufacturer default community strings of `public` and `private` are often unchanged.

In SNMP versions 1 and 2c, access is controlled using a plaintext community string, and if we know the name, we can gain access to it.Encryption and authentication were only added in SNMP version 3.

```shell-session
Kage2519@htb[/htb]$ snmpwalk -v 2c -c public 10.129.42.253 1.3.6.1.2.1.1.5.0
```

```shell-session
Kage2519@htb[/htb]$ snmpwalk -v 2c -c private  10.129.42.253 
```

A tool such as [onesixtyone](https://github.com/trailofbits/onesixtyone) can be used to brute force the community string names using a dictionary file of common community strings such as the `dict.txt` file included in the GitHub repo for the tool.