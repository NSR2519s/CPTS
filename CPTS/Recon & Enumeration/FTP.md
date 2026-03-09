- The FTP runs within the application layer of the TCP/IP protocol stack.
- Thus, it is on the same layer as `HTTP` or `POP`.
##### How it works???

- Let us imagine that we want to upload local files to a server and download other files using the [FTP](https://datatracker.ietf.org/doc/html/rfc959) protocol.
- In an FTP connection, two channels are opened.
- First, the client and server establish a control channel through `TCP port 21`.
- The client sends commands to the server, and the server returns status codes.
- Then both communication participants can establish the data channel via `TCP port 20`.
- Active vs Passive FTPs:- 

| Active FTP                                                                                                                    | Passive FTP                                                                                         |
| ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| FTP client initiates the connection <br>with the FTP server                                                                   | FTP client inititates the connection <br>with the FTP server                                        |
| Client informs the server which <br>client-side port to transmit the <br>responses to                                         | Here, the server announces a port through which the client can establish the data channel.          |
| However, if a firewall protects <br>the client, the server cannot reply <br>because all external connections <br>are blocked. | Since the client initiates the connection in this method, the firewall does not block the transfer. |
- The FTP service works on various commands and status codes. These are used by client to instruct the server to upload or download files, organize directories or delete files.
- A list of possible status code can be found [here](https://en.wikipedia.org/wiki/List_of_FTP_server_return_codes).
- Usually, we need credentials to use FTP on a server.
- We also need to know that FTP is a `clear-text` protocol that can sometimes be sniffed if conditions on the network are right.
- However, there is also the possibility that a server offers `anonymous FTP`.

#### TFTP

- Trivial File Transfer Protocol(TFTP) is simpler than FTP and performs file transfers between client and server processes.
- TFTP salient features:- 
	1. Does not provide user authentication.
	2. While FTP uses TCP, TFTP uses UDP.
	3. Sets limits on access based on read and write permissions of a file in the OS.
	4. Hence TFTP is less secure. 
- Let us take a look at a few commands of `TFTP`:

|**Commands**|**Description**|
|---|---|
|`connect`|Sets the remote host, and optionally the port, for file transfers.|
|`get`|Transfers a file or set of files from the remote host to the local host.|
|`put`|Transfers a file or set of files from the local host onto the remote host.|
|`quit`|Exits tftp.|
|`status`|Shows the current status of tftp, including the current transfer mode (ascii or binary), connection status, time-out value, and so on.|
|`verbose`|Turns verbose mode, which displays additional information during file transfer, on or off.|
Unlike FTP client, TFTP does not have a directory listing functionality.

#### Default Configurtion

- One of the most used FTP servers on Linux-based distributions is [vsFTPd](https://security.appspot.com/vsftpd.html).
- The default configuration of vsFTPd can be found in `/etc/vsftpd.conf`, and some settings are already predefined by default.
- The vsFTPd manual can be accessed here - http://vsftpd.beasts.org/vsftpd_conf.html.

##### vsFTPd Config File

```shell-session
Kage2519@htb[/htb]$ cat /etc/vsftpd.conf | grep -v "#"
```

| **Setting**                                          | **Description**                                                                                          |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `listen=NO`                                          | Run from inetd or as a standalone daemon?                                                                |
| `listen_ipv6=YES`                                    | Listen on IPv6 ?                                                                                         |
| `anonymous_enable=NO`                                | Enable Anonymous access?                                                                                 |
| `local_enable=YES`                                   | Allow local users to login?                                                                              |
| `dirmessage_enable=YES`                              | Display active directory messages when users go into certain directories?                                |
| `use_localtime=YES`                                  | Use local time?                                                                                          |
| `xferlog_enable=YES`                                 | Activate logging of uploads/downloads?                                                                   |
| `connect_from_port_20=YES`                           | Connect from port 20?                                                                                    |
| `secure_chroot_dir=/var/run/vsftpd/empty`            | Name of an empty directory                                                                               |
| `pam_service_name=vsftpd`                            | This string is the name of the PAM service vsftpd will use.                                              |
| `rsa_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem` | The last three options specify the location of the RSA certificate to use for SSL encrypted connections. |

- In addition, there is a file called `/etc/ftpusers` that we also need to pay attention to, as this file is used to deny certain users access to the FTP service.

##### Dangerous Settings

Common dangerous configurations for vsFTPd that can help any exploiter are listed below:- 

| **Setting**                    | **Description**                                                                    |
| ------------------------------ | ---------------------------------------------------------------------------------- |
| `anonymous_enable=YES`         | Allowing anonymous login?                                                          |
| `anon_upload_enable=YES`       | Allowing anonymous to upload files?                                                |
| `anon_mkdir_write_enable=YES`  | Allowing anonymous to create new directories?                                      |
| `no_anon_password=YES`         | Do not ask anonymous for password?                                                 |
| `anon_root=/home/username/ftp` | Directory for anonymous.                                                           |
| `write_enable=YES`             | Allow the usage of FTP commands: STOR, DELE, RNFR, RNTO, MKD, RMD, APPE, and SITE? |
- Often when logging into an FTP server, the `response code 220` is displayed with the banner of the FTP server. This banner often contains the description of the `service` and even the `version` of it.
- One of the most common configurations of an FTP server is to allow anonymous access, which does not require legitimate credentials but provides access to some files.

##### vsFTPd Status

- Post login to get the first overview of the server's settings, we can use the following command:
```shell-session
ftp> status

Connected to 10.129.14.136.
No proxy connection.
Connecting using address family: any.
Mode: stream; Type: binary; Form: non-print; Structure: file
Verbose: on; Bell: off; Prompting: on; Globbing: on
Store unique: off; Receive unique: off
Case: off; CR stripping: on
Quote control characters: on
Ntrans: off
Nmap: off
Hash mark printing: off; Use of PORT cmds: on
Tick counter printing: off
```

Some commands can be used to show us more information that we can use for our purposes like ==`debug`== and ==`trace`==.

##### vsFTPd Detailed Output

```shell-session
ftp> debug

Debugging on (debug=1).


ftp> trace

Packet tracing on.


ftp> ls

---> PORT 10,10,14,4,188,195
200 PORT command successful. Consider using PASV.
---> LIST
150 Here comes the directory listing.
-rw-rw-r--    1 1002     1002      8138592 Sep 14 16:54 Calender.pptx
drwxrwxr-x    2 1002     1002         4096 Sep 14 17:03 Clients
drwxrwxr-x    2 1002     1002         4096 Sep 14 16:50 Documents
drwxrwxr-x    2 1002     1002         4096 Sep 14 16:50 Employees
-rw-rw-r--    1 1002     1002           41 Sep 14 16:45 Important Notes.txt
226 Directory send OK.
```

|**Setting**|**Description**|
|---|---|
|`dirmessage_enable=YES`|Show a message when they first enter a new directory?|
|`chown_uploads=YES`|Change ownership of anonymously uploaded files?|
|`chown_username=username`|User who is given ownership of anonymously uploaded files.|
|`local_enable=YES`|Enable local users to login?|
|`chroot_local_user=YES`|Place local users into their home directory?|
|`chroot_list_enable=YES`|Use a list of local users that will be placed in their home directory?|

| **Setting**             | **Description**                                                                  |
| ----------------------- | -------------------------------------------------------------------------------- |
| `hide_ids=YES`          | All user and group information in directory listings will be displayed as "ftp". |
| `ls_recurse_enable=YES` | Allows the use of recurse listings.                                              |
 **Note**: - These configurations affect our ability to exploit an FTP service.
For example, if `hide_id=YES` setting is present, the UID and GUID representation of the service will be overwritten, making it more difficult for us to identify with which rights these files are written and uploaded.

```shell-session
ftp> ls

---> TYPE A
200 Switching to ASCII mode.
ftp: setsockopt (ignored): Permission denied
---> PORT 10,10,14,4,223,101
200 PORT command successful. Consider using PASV.
---> LIST
150 Here comes the directory listing.
-rw-rw-r--    1 ftp     ftp      8138592 Sep 14 16:54 Calender.pptx
drwxrwxr-x    2 ftp     ftp         4096 Sep 14 17:03 Clients
drwxrwxr-x    2 ftp     ftp         4096 Sep 14 16:50 Documents
drwxrwxr-x    2 ftp     ftp         4096 Sep 14 16:50 Employees
-rw-rw-r--    1 ftp     ftp           41 Sep 14 16:45 Important Notes.txt
-rw-------    1 ftp     ftp            0 Sep 15 14:57 testupload.txt
226 Directory send OK.
```

As we can see in the above example the `hide_id=YES` configuration prevents local usernames from being revealed just displaying `ftp` in their places.

##### Recursive Listing

- Another helpful setting we can use for out purposes is the `ls_recurse_enabled=YES`.
- This provides a better overview of the FTP directory structure. 
-  If enabled we can simple use `ftp> ls -R` to get a complete overview of the ftp server. ==**This is beneficial**==

##### Downloading a File

- After using the `ls` command to list the available files and directories we can use the `ftp> get *xyz*` command to download any file we want.

######  Downloading All Available Files 

- We also can download all the files and folders we have access to at once.
- However, this can cause alarms because no one from the company usually wants to download all files and content all at once.

```shell-session
Kage2519@htb[/htb]$ wget -m --no-passive ftp://anonymous:anonymous@10.129.14.136
```

- Once we have downloaded all the files, `wget` will create a directory with the name of the IP address of our target. All downloaded files are stored there, which we can then inspect locally.

##### Uploading a File

- Next, we can check if we have the permissions to upload files to the FTP server.
- The attitude that internal network components cannot be accessed from the outside means that the hardening of internal systems is often neglected and leads to misconfigurations.
- The ability to upload files to the FTP server connected to a web server increases the likelihood of gaining direct access to the webserver and even a reverse shell that allows us to execute internal system commands and perhaps even escalate our privileges.

```shell-session
Kage2519@htb[/htb]$ touch testupload.txt
```

- With the `PUT` command, we can upload files in the current folder to the FTP server.
```shell-session
ftp> put testupload.txt 
```

#### Footprinting the Service

- Footprinting using various network scanners is also a handy and useful approach.
- Most widely used tool for footprinting is ==**NMAP**==
##### Nmap FTP Scripts

- We can usually find all NSE scripts related to FTP using the following command:- 
```shell-session
Kage2519@htb[/htb]$ find / -type f -name ftp* 2>/dev/null | grep scripts
```

- As we already know, the FTP server usually runs on the standard TCP port 21, which we can scan using Nmap. We also use the version scan (`-sV`), aggressive scan (`-A`), and the default script scan (`-sC`) against our target
- The `ftp-syst`, for example, executes the `STAT` command, which displays information about the FTP server status.
- The default `Sc` scan automatically runs `ftp-anon`, `ftp-bounce`, `ftp-syst` scripts however it does not run the more complicated vulnerability detection scripts.
- The complex can be run individually or altogether with the following command:-

**If you want to run all FTP scripts:**
`nmap -p 21 --script "ftp-*" <target>`

Or only **vulnerability-related FTP scripts**:
`nmap -p 21 --script "ftp-*,vuln" <target>`

###### Nmap Script Trace

- Nmap also provides the ability to trace the progress of NSE scripts at the network level if we use the `--script-trace` option in our scans.

##### Service Interaction

- If necessary, we can, of course, use other applications such as `netcat` or `telnet` to interact with the FTP server.
```shell-session
Kage2519@htb[/htb]$ nc -nv 10.129.14.136 21
```

```shell-session
Kage2519@htb[/htb]$ telnet 10.129.14.136 21
```

- Sometimes FTP server runs with TLS/SSL encryption.
- Then we need a client that can handle TLS/SSL like `openssl`.

```shell-session
Kage2519@htb[/htb]$ openssl s_client -connect 10.129.14.136:21 -starttls ftp
```

- OpenSSL is useful because we can see the TLS certificate which allows us to recognize the `hostname` and in most cases also an `email address` for the organization or company.