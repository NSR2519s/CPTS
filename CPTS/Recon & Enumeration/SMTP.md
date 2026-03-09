
- The `Simple Mail Transfer Protocol` (`SMTP`) is a protocol for sending emails in an IP network.
### How SMTP Works

1. **You (the Mail User Agent / MUA)** write your email and hand it to the first post office — the **Mail Submission Agent (MSA)**.  
    _Example: Outlook, Thunderbird, Gmail app._
    
2. The **MSA** checks:
    
    - Is the sender real? (authentication)
        
    - Is this allowed? (spam/size rules)
        
    - If yes → it passes it on to the **Mail Transfer Agent (MTA)**.
        
3. The **MTA** is like a postal hub:
    
    - It looks up the recipient’s address using **DNS** (MX records).
        
    - It then sends the email over the internet to the **recipient’s MTA**.
        
4. The recipient’s **MTA** hands the mail to the **Mail Delivery Agent (MDA)**.
    
    - The MDA puts it into the recipient’s mailbox.
        
5. The recipient uses **IMAP or POP3** to fetch it and read it.
    

---

#### The Highway Details

- **Ports**:
    
    - `25` → Traditional SMTP (server-to-server)
        
    - `587` → Sending from clients (authenticated) with STARTTLS
        
    - `465` → Encrypted SMTP over SSL (old but still around)
        
- **Encryption**: Without STARTTLS/SSL, SMTP sends everything in **plain text** (including your password 😬).
    
- **Security Tricks**:
    
    - **ESMTP** = Modern SMTP with extensions like `STARTTLS` and `AUTH`.
        
    - **SPF/DKIM** = Helps verify senders, fight spam.
        
    - **SMTP-Auth** = Only real users can send through the server.
        

---

#### Why Hackers Love Bad SMTP Configs

- **Open Relay**: A badly configured SMTP server that will send mail for _anyone_.  
    → Used for mass spam or phishing.
    
- **Mail Spoofing**: Faking the “From” address to look like it’s from someone else.
    

---

💡 **One-line memory hook**:

> _MUA → MSA → MTA → MDA → Mailbox._  
> Think: _User → Submission → Transfer → Delivery → Access._

- ESMTP uses TLS, which is done after the `EHLO` command by sending `STARTTLS`.
- This initializes the SSL-protected SMTP connection, and from this moment on, the entire connection is encrypted, and therefore more or less secure. Now [AUTH PLAIN](https://www.samlogic.net/articles/smtp-commands-reference-auth.htm) extension for authentication can also be used safely.

### Default Configuration

**Syntax**:- `cat /etc/postfix/main.cf | grep -v "#" | sed -r "/^\s*$/d"`

The sending and communication are also done by special commands that cause the SMTP server to do what the user requires.

|**Command**|**Description**|
|---|---|
|`AUTH PLAIN`|AUTH is a service extension used to authenticate the client.|
|`HELO`|The client logs in with its computer name and thus starts the session.|
|`MAIL FROM`|The client names the email sender.|
|`RCPT TO`|The client names the email recipient.|
|`DATA`|The client initiates the transmission of the email.|
|`RSET`|The client aborts the initiated transmission but keeps the connection between client and server.|
|`VRFY`|The client checks if a mailbox is available for message transfer.|
|`EXPN`|The client also checks if a mailbox is available for messaging with this command.|
|`NOOP`|The client requests a response from the server to prevent disconnection due to time-out.|
|`QUIT`|The client terminates the session.|
- To interact with the SMTP server, we can use the `telnet` tool to initialize a TCP connection with the SMTP server.
- The actual initialization of the session is done with the command mentioned above, `HELO` or `EHLO`.

#### Telnet-HELO/EHLO

**Syntax**:- `telnet <Target IP> 25`

- The command `VRFY` can be used to enumerate existing users on the system.

- Depending on how the SMTP server is configured, the SMTP server may issue `code 252` and confirm the existence of a user that does not exist on the system.

- A list of all SMTP response codes can be found [here](https://serversmtp.com/smtp-error/).


#### Telnet -VRFY

```telnet <Target IP> 25

VRFY root

VRFY cry0l1t3

VRFY testuser
```

#### Send an Email

Command line is used to send an email in the same way as a normal email client.

### Dangerous Setting

- To prevent the sent emails from being filtered by spam filters and not reaching the recipient, the sender can use a relay server that the recipient trusts.
- Often, administrators have no overview of which IP ranges they have to allow. This results in a misconfiguration of the SMTP server that we will still often find in external and internal penetration tests.
#### Open Relay Configuration

`mynetworks = 0.0.0.0/0`

**Note**:- With this setting, this SMTP server can send fake emails and thus initialize communication between multiple parties. Another attack possibility would be to spoof the email and read it.


### Footprinting the Service

- The default Nmap scripts include `smtp-commands`, which uses the `EHLO` command to list all possible commands that can be executed on the target SMTP server.
- **Syntax**:- `sudo nmap 10.129.14.128 -sC -sV -p25`

- However, we can also use the [smtp-open-relay](https://nmap.org/nsedoc/scripts/smtp-open-relay.html) NSE script to identify the target SMTP server as an open relay using 16 different tests.
- **Syntax**:- `sudo nmap <Target IP -p25 --script smtp-open-relay -v`

