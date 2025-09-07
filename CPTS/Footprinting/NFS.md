
- `Network File System` (`NFS`) is a network file system developed by Sun Microsystems and has the same purpose as SMB.Its purpose is to access file systems over a network as if they were local.
- [NFS](https://en.wikipedia.org/wiki/Network_File_System) is used between Linux and Unix systems. This means that NFS clients cannot communicate directly with SMB servers.
- `NFS` has several versions:

| **Version** | **Features**                                                                                                                                                                                                                                                         |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `NFSv2`     | It is older but is supported by many systems and was initially operated entirely over UDP.                                                                                                                                                                           |
| `NFSv3`     | It has more features, including variable file size and better error reporting, but is not fully compatible with NFSv2 clients.                                                                                                                                       |
| `NFSv4`     | It includes Kerberos, works through firewalls and on the Internet, no longer requires portmappers, supports ACLs, applies state-based operations, and provides performance improvements and high security. It is also the first version to have a stateful protocol. |
- A significant advantage of NFSv4 over its predecessors is that only one UDP or TCP port `2049` is used to run the service, which simplifies the use of the protocol across firewalls.
- NFS is based on the [Open Network Computing Remote Procedure Call](https://en.wikipedia.org/wiki/Sun_RPC) (`ONC-RPC`/`SUN-RPC`) protocol exposed on `TCP` and `UDP` ports `111`, which uses [External Data Representation](https://en.wikipedia.org/wiki/External_Data_Representation) (`XDR`) for the system-independent exchange of data.
- The NFS protocol has `no` mechanism for `authentication` or `authorization`. Instead, authentication is completely shifted to the RPC protocol's options.
- The most common authentication is via UNIX `UID`/`GID` and `group memberships`, which is why this syntax is most likely to be applied to the NFS protocol.

### Default Configuration

- NFS is not difficult to configure because there are not as many options as FTP or SMB have.
- The `/etc/exports` file contains a table of physical filesystems on an NFS server accessible by the clients.
#### Exports File

- The default `exports` file also contains some examples of configuring NFS shares.
- First, the folder is specified and made available to others, and then the rights they will have on this NFS share are connected to a host or a subnet.
- Finally, additional options can be added to the hosts or subnets.
```shell-session
Kage2519@htb[/htb]$ cat /etc/exports 

# /etc/exports: the access control list for filesystems which may be exported
#               to NFS clients.  See exports(5).
#
# Example for NFSv2 and NFSv3:
# /srv/homes       hostname1(rw,sync,no_subtree_check) hostname2(ro,sync,no_subtree_check)
#
# Example for NFSv4:
# /srv/nfs4        gss/krb5i(rw,sync,fsid=0,crossmnt,no_subtree_check)
# /srv/nfs4/homes  gss/krb5i(rw,sync,no_subtree_check)
```

| **Option**         | **Description**                                                                                                                             |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `rw`               | Read and write permissions.                                                                                                                 |
| `ro`               | Read only permissions.                                                                                                                      |
| `sync`             | Synchronous data transfer. (A bit slower)                                                                                                   |
| `async`            | Asynchronous data transfer. (A bit faster)                                                                                                  |
| `secure`           | Ports above 1024 will not be used.                                                                                                          |
| `insecure`         | Ports above 1024 will be used.                                                                                                              |
| `no_subtree_check` | This option disables the checking of subdirectory trees.                                                                                    |
| `root_squash`      | Assigns all permissions to files of root UID/GID 0 to the UID/GID of anonymous, which prevents `root` from accessing files on an NFS mount. |
### Dangerous Setting

|**Option**|**Description**|
|---|---|
|`rw`|Read and write permissions.|
|`insecure`|Ports above 1024 will be used.|
|`nohide`|If another file system was mounted below an exported directory, this directory is exported by its own exports entry.|
|`no_root_squash`|All files created by root are kept with the UID/GID 0.|

### Footprinting the Service

#### Nmap

**Syntax**: `sudo nmap <Target IP> -p111,2049 -sV -sC`

- The `rpcinfo` NSE script retrieves a list of all currently running RPC services, their names and descriptions, and the ports they use.
- Also, for NFS, Nmap has some NSE scripts that can be used for the scans. These can then show us, for example, the `contents` of the share and its `stats`.
**Syntax**: `sudo nmap --script nfs* <Target IP> -sV -p111,2049`

- Once we have discovered such an NFS service, we can mount it on our local machine.
#### Show Available NFS Shares

**Syntax**: `showmount -e <Target IP>`

#### Mounting  NFS Share

**Syntax**:
```
mkdir target-NFS
sudo mount -t nfs <Target IP>:/ ./target-NFS/ -o nolock
cd target-NFS
tree .
```

#### List Contents with Usernames & Group Names

**Syntax**:`ls -l mnt/nfs`

#### List contents with UIDs & GUIDs

**Syntax**: `ls -ldn mnt/nfs/'

This command shows which users have what rights on the nfs directory

Eg:- `drwx------ 2 65534 65534 65536 Nov 11  2021 /mnt/nfs/`

The directory is owned by **UID 65534 / GID 65534**, which usually maps to the `nobody:nogroup` account. In NFS, that’s typically the **squash mapping** (the server maps unknown UIDs to `nobody` for security).

**Note**: It is important to note that if the `root_squash` option is set, we cannot edit the `backup.sh` file even as `root`.

- We can also use NFS for further escalation.

#### Unmounting

**Syntax**: ```
```
cd ..
sudo unmount ./target-nfs
```