- `Server Message Block` (`SMB`) is a client-server protocol that regulates access to files and entire directories and other network resources such as printers, routers, or interfaces released for the network.
- The main application area of the protocol has been the Windows operating system series in particular, however now SMB is used in Linux and Unix distributions as well.
- ==The SMB protocol enables the client to communicate with other participants in the same network to access files or services shared with it on the network.==
- In IP networks, SMB uses TCP protocol for this purpose, which provides for a three-way handshake between client and server before a connection is finally established.
- A SMB server can provide arbitrary parts of its local file system as shares.
- Access rights are defined by `Access Control Lists` (`ACL`).
- They can be controlled based on attributes such as `execute`, `read`, and `full access` for individual users or user groups.

### Samba

- There is an alternative implementation of the SMB server called Samba.
- It is developed for Unix-based operating systems.
- Samba implements the **Common Internet File System** (`CIFS`) network protocol. [CIFS](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-cifs/934c2faa-54af-4526-ac74-6a24d126724e) is a dialect of SMB, meaning it is a specific implementation of the SMB protocol originally created by Microsoft.
- This allows Samba to communicate effectively with newer Windows systems. Therefore, it is often referred to as SMB/CIFS.
- `CIFS` is considered a specific version of the SMB protocol, primarily aligning with `SMB version 1`.
- When SMB commands are transmitted over Samba to an older NetBIOS service, connections typically occur over TCP ports `137`, `138`, and `139`.In contrast, CIFS operates over TCP port `445` exclusively.
- `SMB 2` and `SMB 3`, which offer improvements and are preferred in modern infrastructures, while older versions like `SMB 1` (`CIFS`) are considered outdated but may still be used in specific environments.

|**SMB Version**|**Supported**|**Features**|
|---|---|---|
|CIFS|Windows NT 4.0|Communication via NetBIOS interface|
|SMB 1.0|Windows 2000|Direct connection via TCP|
|SMB 2.0|Windows Vista, Windows Server 2008|Performance upgrades, improved message signing, caching feature|
|SMB 2.1|Windows 7, Windows Server 2008 R2|Locking mechanisms|
|SMB 3.0|Windows 8, Windows Server 2012|Multichannel connections, end-to-end encryption, remote storage access|
|SMB 3.0.2|Windows 8.1, Windows Server 2012 R2||
|SMB 3.1.1|Windows 10, Windows Server 2016|Integrity checking, AES-128 encryption|
- In a SMB network, each host participates in the same `workgroup`. A workgroup is a group name that identifies an arbitrary collection of computers and their resources on an SMB network
- IBM developed an `application programming interface` (`API`) for networking computers called the `Network Basic Input/Output System` (`NetBIOS`).
- The NetBIOS API provided a blueprint for an application to connect and share data with other computers. In a NetBIOS environment, when a machine goes online, it needs a name, which is done through the so-called `name registration` procedure.
- Either each host reserves its hostname on the network, or the [NetBIOS Name Server](https://networkencyclopedia.com/netbios-name-server-nbns/) (`NBNS`) is used for this purpose. It also has been enhanced to [Windows Internet Name Service](https://networkencyclopedia.com/windows-internet-name-service-wins/) (`WINS`).

#### Default Configuration

Samba offers a wide range of [settings](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html) that we can configure.

```shell-session
Kage2519@htb[/htb]$ cat /etc/samba/smb.conf | grep -v "#\|\;" 
```

Let us look at some of the settings to understand how the shares are configured in Samba.

|**Setting**|**Description**|
|---|---|
|`[sharename]`|The name of the network share.|
|`workgroup = WORKGROUP/DOMAIN`|Workgroup that will appear when clients query.|
|`path = /path/here/`|The directory to which user is to be given access.|
|`server string = STRING`|The string that will show up when a connection is initiated.|
|`unix password sync = yes`|Synchronize the UNIX password with the SMB password?|
|`usershare allow guests = yes`|Allow non-authenticated users to access defined share?|
|`map to guest = bad user`|What to do when a user login request doesn't match a valid UNIX user?|
|`browseable = yes`|Should this share be shown in the list of available shares?|
|`guest ok = yes`|Allow connecting to the service without using a password?|
|`read only = yes`|Allow users to read files only?|
|`create mask = 0700`|What permissions need to be set for newly created files?|

#### Dangerous Setting

A lot of times the settings that increase ease of access for the SMB shares also make it more vulnerable.

|**Setting**|**Description**|
|---|---|
|`browseable = yes`|Allow listing available shares in the current share?|
|`read only = no`|Forbid the creation and modification of files?|
|`writable = yes`|Allow users to create and modify files?|
|`guest ok = yes`|Allow connecting to the service without using a password?|
|`enable privileges = yes`|Honor privileges assigned to specific SID?|
|`create mask = 0777`|What permissions must be assigned to the newly created files?|
|`directory mask = 0777`|What permissions must be assigned to the newly created directories?|
|`logon script = script.sh`|What script needs to be executed on the user's login?|
|`magic script = script.sh`|Which script should be executed when the script gets closed?|
|`magic output = script.out`|Where the output of the magic script needs to be stored?|

#### Accessing the  SMB

##### SMBclient- Connecting to the Share

**Syntax:**  `smbclient -N -L //10.129.14.128`
**Eg:** `smbclient //10.129.14.128/notes`

##### Downloading Files from SMB
**Syntax:** `get xyz.txt`

##### Uploading a file to the SMB share
**Syntax**: `put xyz.txt`

- From the administrative point of view, we can check these connections using `smbstatus`. This can also show a=other machines connected to the share.
- With domain-level security, the samba server acts as a member of a Windows domain.
- Each domain has at least one domain controller, usually a Windows NT server providing password authentication.
- The domain controllers keep track of users and passwords in their own `NTDS.dit` and `Security Authentication Module` (`SAM`) and authenticate each user when they log in for the first time and wish to access another machine's share.

### Footprinting the Service

- NMAP has many options and NSE scripts that examine the target's SMB service.
- However, looking at the service manually can help us investigate in more detail and faster.
- Therefore we need to investigate using other tools.

#### NMAP

```shell-session
sudo nmap 10.129.14.128 -sV -sC -p139,445
```

#### RPCclient

- RPCclient is a tool to perform MS-RPC functions.
- **Syntax**: `rpcclient -U "" <Target IP>`
- RPCclient offers many different requests such as:-

| **Query**                 | **Description**                                                    |
| ------------------------- | ------------------------------------------------------------------ |
| `srvinfo`                 | Server information.                                                |
| `enumdomains`             | Enumerate all domains that are deployed in the network.            |
| `querydominfo`            | Provides domain, server, and user information of deployed domains. |
| `netshareenumall`         | Enumerates all available shares.                                   |
| `netsharegetinfo <share>` | Provides information about a specific share.                       |
| `enumdomusers`            | Enumerates all domain users.                                       |
| `queryuser <RID>`         | Provides information about a specific user.                        |
##### RPCclient - User Enumeration

- `enumdomusers` - can be used to enumerate domain users and their rid value.
- `queryuser <RID>` - can be used to find additional details about specific users based on their RIDs.
- We can use the results to identify the group's RID, which we can then use to retrieve information from the entire group using `querygroup <RID>`
- However, not all commands are available to all users.
- Further we can use RPCclient to **BruteForce** user RIDs to get more information.
- **Bruteforce Syntax**: `for i in $(seq 500 1100);do rpcclient -N -U "" <Target IP> -c "queryuser 0x$(printf '%x\n' $i)" | grep "User Name\|user_rid\|group_rid" && echo "";done`

#### ImPacket -Samrdump.py

- Samrdump.py can also be used to BruteForce SMB users.
- **Syntax**: `samrdump.py <Target IP>`
- The information we have already obtained with `rpcclient` can also be obtained using other tools like [SMBMap](https://github.com/ShawnDEvans/smbmap) and [CrackMapExec](https://github.com/byt3bl33d3r/CrackMapExec) tools.

#### SMBmap

- **Syntax**: `smbmap -H <Target IP>`

#### CrackMapExecls

- **Syntax**: `crackmapexec smb <Target IP> --shares -u '' -p ''`

#### Enum4Linux-ng - Installation & Enumeration

- Another tool worth mentioning is the so-called [enum4linux-ng](https://github.com/cddmp/enum4linux-ng), which is based on an older tool, enum4linux.
- **Install**: `git clone https://github.com/cddmp/enum4linux-ng.git'
	`cd enum4linux-ng`
	`pip3 install -r requirements.txt`

- **Enumeration**: `./enum4linux-ng.py <Target IP> -A`