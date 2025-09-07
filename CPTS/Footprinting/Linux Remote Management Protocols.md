
### SSH (Secure Shell)

- **Purpose**: Encrypted, direct remote connection over insecure networks.
    
- **Default Port**: TCP/22.
    
- **Cross-platform**: Native on Linux/macOS, available on Windows (via OpenSSH or other clients).
    
- **Implementations**:
    
    - _Original commercial SSH_ (by SSH Communication Security).
        
    - _OpenSSH_ (open-source fork, widely used).
        

#### SSH Versions

- **SSH-1**: Vulnerable (e.g., MITM attacks).
    
- **SSH-2**: Secure, faster, more stable → **always use**.
    

#### Uses

- Remote shell (CLI/GUI).
    
- File transfer (SCP, SFTP).
    
- Port forwarding/tunneling.
    
- Automation via commands/scripts.
    

---

### Authentication Methods in OpenSSH

1. Password authentication
    
2. Public-key authentication
    
3. Host-based authentication
    
4. Keyboard-interactive
    
5. Challenge-response
    
6. GSSAPI
    

---

#### Public Key Authentication (Preferred)

- **Step 1: Server authentication**
    
    - Server sends public host key → client verifies it.
        
    - _Risk only at first contact_: MITM possible if host key not verified.
        
- **Step 2: Client authentication**
    
    - Instead of password, client uses private key (with passphrase).
        
    - Public key stored on server.
        
    - Server challenges client → client solves with private key → proves legitimacy.
        
    - **Advantage**: Enter passphrase once per session, works across multiple servers.
        

---

### OpenSSH Default Config (sshd_config)

Minimal defaults; most options are commented out.

Example (`/etc/ssh/sshd_config`):

```
Include /etc/ssh/sshd_config.d/*.conf
ChallengeResponseAuthentication no
UsePAM yes
X11Forwarding yes
PrintMotd no
AcceptEnv LANG LC_*
Subsystem sftp /usr/lib/openssh/sftp-server
```

⚠️ **2016 Vulnerability**: OpenSSH 7.2p1 → Command injection in X11 forwarding.

---

### Dangerous/Misconfigured Settings

|Setting|Risk/Description|
|---|---|
|`PasswordAuthentication yes`|Enables password logins → brute-forceable.|
|`PermitEmptyPasswords yes`|Allows accounts with empty passwords.|
|`PermitRootLogin yes`|Direct root logins → major attack vector.|
|`Protocol 1`|Uses outdated, insecure SSH-1.|
|`X11Forwarding yes`|GUI forwarding → vulnerable to exploits.|
|`AllowTcpForwarding yes`|Can abuse for pivoting/tunneling.|
|`PermitTunnel yes`|Enables tunneling → possible misuse.|
|`DebianBanner yes`|Leaks system info (OS/distribution).|

---

### Attacker’s View

- **Password-based auth** = brute-force target.
    
- Common password weaknesses: predictable patterns (adding numbers/symbols at end, lazy substitutions).
    
- Tools use password mutation rules to exploit these habits.
    

---

### Defender’s View – Hardening SSH

- Disable password auth → enforce public key auth.
    
- Disable root login (`PermitRootLogin no`).
    
- Enforce strong key sizes (RSA 4096+, Ed25519).
    
- Disable Protocol 1 (`Protocol 2` only).
    
- Limit users/groups allowed to log in.
    
- Restrict TCP forwarding, tunneling, X11 forwarding unless required.
    
- Monitor logs for brute-force attempts.
    
- Use fail2ban or similar tools.
    

---

✅ Quick Recap Mnemonic: **“S.A.F.E. SSH”**

- **S**witch to SSH-2 only
    
- **A**uthenticate via keys (not passwords)
    
- **F**orbid root login
    
- **E**nable minimal features (disable forwarding/tunnels unless needed)
    

## Footprinting the Service


### SSH-Audit
- One of the tools we can use to fingerprint the SSH server is [ssh-audit](https://github.com/jtesta/ssh-audit).
- It checks the client-side and server-side configuration and shows some general information and which encryption algorithms are still used by the client and server.

`git clone https://github.com/jtesta/ssh-audit.git && cd ssh-audit`
`./ssh-audit.py <Target IP>`

#### Change Authentication Method

Normal login:- 

**Syntax**:- `ssh -v cry0l1t3@<Target IP>`

For potential brute-force attacks, we can specify the authentication method with the SSH client option `PreferredAuthentications`.

`ssh -v cry0l1t3@<Target IP> -o PreferredAuthentications=password`

### Rsync

- [Rsync](https://linux.die.net/man/1/rsync) is a fast and efficient tool for locally and remotely copying files.
- It is highly versatile and well-known for its delta-transfer algorithm.
- By default, it uses port `873` and can be configured to use SSH for secure file transfers by piggybacking on top of an established SSH server connection.
- This [guide](https://book.hacktricks.xyz/network-services-pentesting/873-pentesting-rsync) covers some of the ways Rsync can be abused, most notably by listing the contents of a shared folder on a target server and retrieving files.

#### Scanning for Rsync

**Syntax**:- `sudo nmap -sV -p 873 <Target IP>`

#### Probing for Accessible Shares

We can next probe the service a bit to see what we can gain access to.

`nc -nv <Target IP> 873`

#### Enumerating an Open Share

If we find any accessible shares we can probe them further:- 

**Syntax**:- `rsync -av --list-only rsync://<Target IP>/<Share_name>`

From here, we could sync all files to our attack host with the command `rsync -av rsync://127.0.0.1/dev`.

If Rsync is configured to use SSH to transfer files, we could modify our commands to include the `-e ssh` flag, or `-e "ssh -p2222"` if a non-standard port is in use for SSH. This [guide](https://phoenixnap.com/kb/how-to-rsync-over-ssh) is helpful for understanding the syntax for using Rsync over SSH.


### R-Services

- R-Services are a suite of services hosted to enable remote access or issue commands between Unix hosts over TCP/IP.
- `R-services` span across the ports `512`, `513`, and `514` and are only accessible through a suite of programs known as `r-commands`.
- The [R-commands](https://en.wikipedia.org/wiki/Berkeley_r-commands) suite consists of the following programs:

	- rcp (`remote copy`)
	- rexec (`remote execution`)
	- rlogin (`remote login`)
	- rsh (`remote shell`)
	- rstat
	- ruptime
	- rwho (`remote who`)
The table below will provide a quick overview of the most frequently abused commands:- 

| **Command** | **Service Daemon** | **Port** | **Transport Protocol** | **Description**                                                                                                                                                                                                                                                            |
| ----------- | ------------------ | -------- | ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `rcp`       | `rshd`             | 514      | TCP                    | Copy a file or directory bidirectionally from the local system to the remote system (or vice versa) or from one remote system to another. It works like the `cp` command on Linux but provides `no warning to the user for overwriting existing files on a system`.        |
| `rsh`       | `rshd`             | 514      | TCP                    | Opens a shell on a remote machine without a login procedure. Relies upon the trusted entries in the `/etc/hosts.equiv` and `.rhosts` files for validation.                                                                                                                 |
| `rexec`     | `rexecd`           | 512      | TCP                    | Enables a user to run shell commands on a remote machine. Requires authentication through the use of a `username` and `password` through an unencrypted network socket. Authentication is overridden by the trusted entries in the `/etc/hosts.equiv` and `.rhosts` files. |
| `rlogin`    | `rlogind`          | 513      | TCP                    | Enables a user to log in to a remote host over the network. It works similarly to `telnet` but can only connect to Unix-like hosts. Authentication is overridden by the trusted entries in the `/etc/hosts.equiv` and `.rhosts` files.                                     |
The /etc/hosts.equiv file contains a list of trusted hosts and is used to grant access to other systems on the network. When users on one of these hosts attempt to access the system, they are automatically granted access without further authentication.

#### /etc/hosts.equiv

`cat /etc/hostst.equiv`


#### Scanning for R-Services

Now that we have a basic understanding of `r-commands`, let's do some quick footprinting using `Nmap` to determine if all necessary ports are open.

`sudo nmap -sV -p 512,513,514 10.0.17.2`

#### Access Control & Trusted Relationships

- The primary concern for `r-services`, and one of the primary reasons `SSH` was introduced to replace it, is the inherent issues regarding access control for these protocols.
- These services utilize [Pluggable Authentication Modules (PAM)](https://debathena.mit.edu/trac/wiki/PAM) for user authentication onto a remote system; however, they also bypass this authentication through the use of the `/etc/hosts.equiv` and `.rhosts` files on the system.
- The `hosts.equiv` and `.rhosts` files contain a list of hosts (`IPs` or `Hostnames`) and users that are `trusted` by the local host when a connection attempt is made using `r-commands`.
- **Note:** The `hosts.equiv` file is recognized as the global configuration regarding all users on a system, whereas `.rhosts` provides a per-user configuration.


#### Sample .rhosts File

**Syntax**:- `cat .rhosts`

- As we can see from this example, both files follow the specific syntax of `<username> <ip address>` or `<username> <hostname>` pairs.
- Additionally, the `+` modifier can be used within these files as a wildcard to specify anything EG. .
- Misconfigurations in either of these files can allow an attacker to authenticate as another user without credentials, with the potential for gaining code execution.


#### Logging in Using Rlogin

We can successfully log in  the `htb-student` account on the remote host due to the misconfigurations in the `.rhosts` file.

**Syntax**:- `rlogin <Target-IP> -l htb-student`

Once successfully logged in, we can also abuse the `rwho` command to list all interactive sessions on the local network by sending requests to the UDP port 513.

#### Listing Authenticated Users Using Rwho

**Syntax**:- `rwho`

**Result**:-
```shell-session
root     web01:pts/0 Dec  2 21:34
htb-student     workstn01:tty1  Dec  2 19:57  2:25       
```

- From this information, we can see that the `htb-student` user is currently authenticated to the `workstn01` host, whereas the `root` user is authenticated to the `web01` host.

#### Listing Authenticated Users Using Rusers

- To provide additional information in conjunction with `rwho`, we can issue the `rusers` command.

**Syntax**:- `rusers -al <Target IP`

Result:- `htb-student     10.0.17.5:console          Dec 2 19:57     2:25`

